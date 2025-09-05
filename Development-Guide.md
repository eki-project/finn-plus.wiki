# FINN+ Development Guide

## Installation for Development Use

Just as for normal use, you need to install all packages into the Poetry environment:

```
poetry install
```

> [!TIP]
> Consider setting your Poetry cache directory somewhere else than the default if you have limited space!

We recommend sourcing the environment. Usually, its location can be found by running `poetry env info`. If you have issues here, please check out the Poetry documentation.

Now that the environment is sourced:

1. In your IDE of choice (e.g., VS Code), select the interpreter from the environment for your workspace
2. This ensures you get the correct hints and autocompletes

If you need to edit another package as part of your development, change the package to editable in the `pyproject.toml`. Further information is found in the Poetry documentation.

Before running FINN+ for the first time, we recommend running:

```
finn config create .
```

This creates a template config in your cloned FINN+ repository. In this configuration, set:

```YAML
FINN_DEPS: ./deps
```

This places all dependencies local to your FINN+ repository, enabling you to work on multiple FINN versions simultaneously. If you don't plan on changing dependencies, you can leave this to the default value to maintain a single shared dependency directory.

If you want your temporary build files to stay local to your repository as well, add the **absolute** path to your `settings.yaml`:

```YAML
FINN_BUILD_DIR: <path>
```

For more information about configuration, check the [Settings](Settings) wiki page.

You can now start `finn` using:

```
finn run build.py

# or

finn build cfg.yaml model.onnx
```

## Debugging FINN+

To enable debug mode for the FINN+ command line interface:
```bash
FINN_DEBUG=1 finn <your-command>
```

When building custom steps and transformations:
- Use the debug environment variable for basic output
- For more detailed logging, enable the `verbose` flag in the `DataflowBuildConfig`

## FINN+ Execution Flow

When you run the `finn` command, the system performs several initialization steps:

1. Entry point: `src/finn/interface/run_finn.py` initializes the execution
2. Configuration: System reads `settings.yaml` files (local and global)
3. Dependencies resolution:
   - Poetry dependencies (from `pyproject.toml`)
   - External dependencies (configured in `src/finn/interface/manage_deps.py`)
4. Environment setup:
   - `FINN_DEPS`: Points to dependency location
   - `FINN_BUILD_DIR`: Specifies where generated files are stored

After initialization, the system:
1. Creates a `DataflowBuildConfig` object
2. Starts the build flow

> [!WARNING]
> During testing, `finn` is not called directly. See the [VS Code Integration](#vs-code-integration) section for testing-specific setup.

## VS Code Integration

### Environment Setup

Create an `.env` file with the following variables:

```
FINN_ROOT             # Your repository path
FINN_BUILD_DIR        # Temporary files location (e.g., /tmp/FINN_TEST_BUILD_DIR)
FINN_DEPS             # Dependency location
NUM_DEFAULT_WORKERS   # Number of parallel transformation workers
VIVADO_PATH           # Path to Vivado (e.g., .../Vivado/2023.1)
VITIS_PATH            # Path to Vitis
HLS_PATH              # Path to Vitis HLS
```

> [!TIP]
> See the [Settings](Settings) wiki page for detailed information about these variables.

> [!IMPORTANT]
> Run `finn deps update` at least once manually before testing, as the test setup doesn't automatically fetch dependencies.

> [!IMPORTANT]
> `FINN_BUILD_DIR` determines where test-generated files are placed. Consider the [resolution order](https://github.com/eki-project/finn-plus/wiki/Settings#location-of-the-build-files-directory).

### Debugging Configuration

Configure VS Code's debugger by adding this to `.vscode/launch.json`:

```json
{
    "name": "Python Debugger: Run FINN",
    "type": "debugpy",
    "request": "launch",
    "program": "${workspaceFolder}/src/finn/interface/run_finn.py",
    "console": "integratedTerminal",
    "args": "${command:pickArgs}",
    "subProcess": true
}
```

### Testing Configuration

Configure VS Code to use pytest by adding this to `.vscode/settings.json`:

```json
"python.testing.pytestArgs": [
    "tests",
    "src/finn/transformation/fpgadataflow",
    "-n",
    "10",
    "--doctest-modules"
],
"python.testing.unittestEnabled": false,
"python.testing.pytestEnabled": true,
```

> [!IMPORTANT]
> Settings in `.vscode/settings.json` override your `pyproject.toml` testing settings. Update both when changing test configurations.

### Test Environment Variables

Control test execution with these environment variables:

- `FINN_TESTS_ISOLATE_BUILD_DIRS` (default: 1)
  - When set to 1, creates a separate directory for each test
  - Example: `/tmp/FINN_TESTS/test_operator_a`, `/tmp/FINN_TESTS/test_operator_b`, etc.
  - During the test, `FINN_BUILD_DIR` points to the test-specific directory

- `FINN_TESTS_CLEANUP_BUILD_DIRS` (default: 0)
  - When set to 1, removes the test build directory after execution
  - Requires `FINN_TESTS_ISOLATE_BUILD_DIRS=1`
  - Set to 0 by default to allow post-test debugging