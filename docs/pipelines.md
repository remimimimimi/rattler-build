# Actions & Pipelines (prototype)

!!! info
    Pipelines are an experimental feature that is still being prototyped. The
    schema described here is meant to capture the desired behavior so we can
    iterate on the implementation.

Reusable **actions** let you codify build logic outside of `build.script`. An
action is a templated YAML file that declares:

- which interpreter must be used (`language`)
- the environment variables it requires (`inputs`)
- the variables it promises to export (`outputs`)
- the commands to run (single-language script, with special casing for bash /
  cmd.exe)

Recipes switch to a `build.script.pipelines` section, so a script can mix inline
commands with reusable actions.

## Discovery and layout

- By default `rattler-build` looks for actions in
  `$RECIPE_DIR/../actions`. Each file describes one action.
- Override the search root per invocation with the CLI flags `--action-dir`
  and `--extra-action-file` on the `build`, `rebuild`, `test`, and `debug`
  subcommands.
- Actions can also be referenced by absolute/relative path in an `action`
  pipeline step, which makes experimentation easy even before a directory is
  registered.
- Every pipeline file is rendered through the same Jinja context as the recipe,
  so macros and selectors continue to work.

```text
recipes/
├── my-feedstock/
│   ├── recipe.yaml
│   ├── build.sh
│   └── ../actions/
│       ├── toolchain/cmake.yaml
│       └── python/wheel-build.yaml
```

## File schema

```yaml
# actions/toolchain/cmake.yaml
name: toolchain/cmake
version: 0.1.0
description: Configure & build via CMake with ccache enabled

language: bash            # must be one of: bash, cmd.exe, nushell, python, perl,
                          # rscript, ruby, node, nodejs

# Optional metadata to expose both bash and cmd implementations from the same file.
# Only `bash` + `cmd.exe` are allowed in a multi-language definition.
windows_language: cmd.exe

inputs:
  - name: SRC_DIR
    type: path
    required: true
    description: Location of unpacked sources
  - name: BUILD_TYPE
    type: string
    default: Release
    description: CMake build type

outputs:
  - name: PIPELINE_BUILD_DIR
    type: path
    description: Location of the configured build tree

dependencies:
  build:
    - cmake
    - ninja
  host:
    - ccache

env:
  static:
    CCACHE_DIR: ${{ WORK_DIR }}/.ccache

commands:
  bash: |
    set -euxo pipefail
    mkdir -p "${PIPELINE_BUILD_DIR}"
    cmake -S "${SRC_DIR}" -B "${PIPELINE_BUILD_DIR}" \
      -DCMAKE_BUILD_TYPE="${BUILD_TYPE}"
    cmake --build "${PIPELINE_BUILD_DIR}" --parallel "${CPU_COUNT}"

  cmd.exe: |
    @echo on
    if not exist "%PIPELINE_BUILD_DIR%" mkdir "%PIPELINE_BUILD_DIR%"
    cmake -S "%SRC_DIR%" -B "%PIPELINE_BUILD_DIR%" ^
      -DCMAKE_BUILD_TYPE="%BUILD_TYPE%"
    cmake --build "%PIPELINE_BUILD_DIR%" --parallel "%CPU_COUNT%"
```

### Required fields

| Field    | Purpose                                                                 |
|----------|-------------------------------------------------------------------------|
| `name`   | Stable identifier that recipes reference (namespaced by directory)      |
| `version`| Semantic version so recipes can pin behavior                            |
| `language` | Interpreter name from the supported list                              |
| `commands` | Script body for the declared interpreter(s)                           |

### Inputs / outputs

- `inputs` and `outputs` are explicit contracts. At runtime we verify that
  required inputs exist before running any commands and that declared outputs
  were exported after the script finishes.
- Supported types: `string`, `int`, `bool`, `path`, `json`. `bool` values must
  be `true` / `false`. `path` values are normalized to the platform path
  separator.
- Type mismatches (e.g., exporting a non-existent path for a `path` output) are
  treated as runtime errors.
- Inputs without `default` are required. Use `secret: true` to prevent an input
  from being echoed.
- Outputs become environment variables for every subsequent action in the same
  build script.

### Special casing for bash / cmd.exe

- `language` can optionally be accompanied by `windows_language` when you want a
  single pipeline file to ship both implementations.
- `commands.bash` and `commands.cmd.exe` must both be present if
  `windows_language` is set. Only one block executes based on the execution
  platform; we fail fast when both blocks are missing.
- All other interpreters use a single `commands.content` block (or the shortcut
  `commands: |`).

### Dependencies

- Pipelines may declare a `dependencies` block that mirrors recipe requirements
  (`build`, `host`, `run`, etc.).
- When a pipeline is invoked its dependencies are merged into the recipe's
  requirements for the current build. Duplicate specs are de-duplicated using
  the same resolver as the recipe itself.
- All dependencies must be satisfiable in the current platform; otherwise the
  build fails before executing any commands.

```yaml
# actions/python/wheel-build.yaml
name: python/wheel-build
version: 0.1.0
language: python
inputs:
  - name: SRC_DIR
    type: path
    required: true
dependencies:
  build:
    - python
    - pip
commands: |
  import pathlib, subprocess, os
  src = pathlib.Path(os.environ["SRC_DIR"])
  subprocess.run(["python", "-m", "build", src], check=True)
```

## Calling pipelines from build scripts

`build.script` becomes an ordered list of actions. Each action is either `run`
inline code or a `pipeline` reference that executes another file.

```yaml title="recipe.yaml"
build:
  script:
    interpreter: bash
    pipelines:
      - run: |
          echo "Preparing sources at ${SRC_DIR}"
      - action:
          use: toolchain/cmake              # resolves to actions/toolchain/cmake.yaml
          env:
            BUILD_TYPE: Debug               # parameters passed as env variables
      - run: |
          echo "Build output in ${PIPELINE_BUILD_DIR}"
```

### Action semantics

- Actions execute serially. Any non-zero exit code aborts the build.
- The `env` block on a `pipeline` action mirrors the syntax already supported on
  inline scripts. Values are rendered with Jinja before export.
- Pipelines share the same workspace as the calling script; they can read and
  write the same files and inherit already-exported env vars.
- Outputs from a pipeline are injected into the caller's environment only after
  the output contract is validated.
- Pipeline dependencies are merged just-in-time before the action executes, so
  subsequent actions can assume those requirements were already included in the
  environment.

### Runtime behavior

- Before an action runs we populate the child process environment with every
  declared input plus any `env` overrides from the pipeline or action file. The
  build also exposes helper variables such as `RB_ACTION_NAME` (human-friendly
  name), `RB_ACTION_IDENTIFIER` (the `use:` value), and, when outputs exist,
  `RB_ACTION_OUTPUT_FILE`.
- `rattler-build` automatically captures the value of every declared output once
  the pipeline script finishes. Nothing special is required in the pipeline
  code—just `export`/`set` the environment variables as usual. Captured values
  become part of the build environment for any remaining actions.
- Output values are type checked using the schema (`int`, `bool`, `path`,
  `json`, `string`). Missing required outputs cause the build to fail.

## Runtime validation

1. Load and render the pipeline file with Jinja.
2. Validate schema (language, commands, inputs/outputs types).
3. Gather inputs from the current environment, falling back to `default` when
   provided and validating each value against its declared type. Abort if any
   required value is missing.
4. Execute the commands with the configured interpreter.
5. Collect declared outputs from the environment and verify their types/paths.
6. Export validated outputs to subsequent actions.

This validation step is the foundation for later tooling (lint, docs, IDE
support) but the checks themselves live in the runtime so pipelines fail fast
even without extra tooling.

## Next steps

- Flesh out the concrete schema in `recipe.rs` and teach the parser about
  `build.script.actions`.
- Implement discovery + caching for pipeline files, honoring overrides.
- Add a `rattler-build actions lint` command so authors can validate contracts
  before running full builds.
