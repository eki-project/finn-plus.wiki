## General
To debug the FINN+ command line interface, you can pass `FINN_DEBUG=1` with your `finn` command. Additionally, if you want to build your own steps and transformations, you can add debug outputs depending on the variable as well (although for more detailed output, the `verbose` flag in the DataflowBuildConfig should be used!)

## VS Code Integration
To fully utilize VS Code for development, some things have to be adjusted beforehand. We will describe the steps in detail here. Other IDEs are not covered, but you should be able to configure them very similarly.

### 1. Setup 
To begin, you need an `.env` file that has values for all environment variables that FINN usually sets itself, since the testing extension does not go through `src/finn/interface/run_finn.py`, which is the entry point to the `finn` command.

Specifically, you will need to set the following keys:

> [!CAUTION]
> This is work-in-progress, and the list here might not be complete. If a variable is missing, `pytest`s test-collection will tell you which one.

```
FINN_ROOT             (your repository)
FINN_BUILD_DIR        (where to put temporary files - important for development)
FINN_DEPS             (your dependency location)
NUM_DEFAULT_WORKERS   (number of workers used for parallel transformations)
VIVADO_PATH           (path to your vivado directory - such as .../Vivado/2023.1) 
VITIS_PATH            (same as above but for vitis)
HLS_PATH              (same as above but for vitis_hls)
```

> [!TIP]
> For more information about these variables, take a look at the [Configuration](https://github.com/eki-project/finn-plus/wiki/Configuration-and-Running) page in our Wiki!

> [!NOTE]
> For testing and development we would recommend something like `FINN_BUILD_DIR=/tmp/FINN_TEST_BUILD_DIR`, since you will want to delete this directory regularly before it gets too large.

> [!IMPORTANT]
> You need to call `finn deps update` atleast once manually, since the test setups do __not__ execute the default FINN starting process, and therefore don't automatically fetch all dependencies.

### 2. Setting up debugging
You can use VS Code's built-in debugger, both freely and to run tests. Just configure `launch.json` as seen in the documentation. With this example configuration you can simply run any `finn` command with all debugger features (If you have selected your poetry environment's interpreter).

`.vscode/launch.json`:
```JSON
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

### 3. Testing Configuration and doctests
You need to configure VS Code's testing extension to use pytest. Use the integrated wizard for this. 

> [!IMPORTANT]
> Keep in mind that in this setup, the settings in `.vscode/settings.json` will _overwrite_ your `pyproject.toml` testing settings. If you want to push a change to the testing behaviour, you have to adjust this in both files. 

To discover doctests, add the source directory as an argument to your pytest call in `.vscode/settings.json`.
An example configuration snippet could look like this.

`.vscode/settings.json`:
```JSON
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
This configuration would enable `pytest`, use it to discover tests in `tests` and in `src/finn/...`. In order to recognize the doctests in the `src` directory, `--doctest-modules` needs to be passed.