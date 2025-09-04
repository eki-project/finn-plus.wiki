## General
To debug the FINN+ command line interface, you can pass `FINN_DEBUG=1` with your `finn` command. Additionally, if you want to build your own steps and transformations, you can add debug outputs depending on the variable as well (although for more detailed output, the `verbose` flag in the DataflowBuildConfig should be used!)

## What happens if you call `finn`?
Due to the large number of different modules, dependencies and systems working together, there is quite a lot of configuration necessary. Starting at the top, we have `src/finn/interface/run_finn.py` which is the entrypoint for the `finn` command and sets everything in motion.
> [!WARNING]
> Since `finn` is not called during testing, you will have to change some things. Take a look at the [VSCode Integration](https://github.com/eki-project/finn-plus/wiki/Development) section for futher information.

`run_finn.py` reads the `settings.yaml` file, which contains general settings for usage of FINN+. You may have multiple files, for example for seperate FINN+ installations, and global ones as well. How they are resolved is explained below.

From `settings.yaml` and some environment variables, FINN+ knows where to look for the dependencies. FINN+ has two types of dependencies:
- The ones installed per `poetry`, listed in `pyproject.toml`
- The ones configured in `src/finn/interface/manage_deps.py`, such as board packages or external tools

The location of the second type of dependency is set in the environment variable `FINN_DEPS` during runtime. How it is resolved is explained below. 

The other major point is the `FINN_BUILD_DIR` environment variable, which points to where FINN places the files generated during a run. These are useful for debugging, manually modifying the generated FINN kernel, etc. How this location is resolved is also explained below.

After having read `settings.yaml`, existing environment variables and the `finn` command line arguments, all information is read, and the final resolved values for all settings are written into their respective environment variables. Afterwards the run/build configuration is read, a `DataflowBuildConfig` object instantiated, and the flow is started.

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

> [!IMPORTANT]
> In testing, `FINN_BUILD_DIR` determines where the files generated during the tests are placed. When setting the variable, consider the [resolution order](https://github.com/eki-project/finn-plus/wiki/Configuration-and-Running#location-of-the-build-files-directory) for the build directory. 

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

> [!TIP]
> You can provide two environment variables to further configure how testing is done: If `FINN_TESTS_ISOLATE_BUILD_DIRS` (default: 1) is set to 1, for each test a new directory in the directory in `FINN_BUILD_DIR` is created. As an example, this might give you `/tmp/FINN_TESTS/test_operator_a`, `/tmp/FINN_TESTS/test_operator_b`, ... and so on. Additionally, if the flag is set, __during__ the test, `FINN_BUILD_DIR` is set to the test directory (so in our example, `/tmp/FINN_TESTS/test_operator_b`) instead of `/tmp/FINN_TESTS/`. This is reverted after the test is run. 
>
> If `FINN_TESTS_CLEANUP_BUILD_DIRS` (default: 0) is set to 1, the build directory of the test is removed after execution. This requires `FINN_TESTS_ISOLATE_BUILD_DIRS=1`. Setting this flag saves you from having to manually clean up your testing directory once in a while, but removes any possibility to debug the generated data after the test is run, which is why we default it to `0`.   