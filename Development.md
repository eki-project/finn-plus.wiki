## General
- To debug the FINN+ command line interface, you can pass `FINN_DEBUG=1` with your `finn` command. Additionally, if you want to build your own steps and transformations, you can add debug outputs depending on the variable as well (although for more detailed output, the `verbose` flag in the DataflowBuildConfig should be used!)

## VS Code Integration
To fully utilize VS Code for development, some things have to be adjusted beforehand:
- You need an `.env` file that has values for all environment variables that FINN usually sets itself, since the testing extension does not go through `run_finn.py`

Specifically, you will need to set the following keys:

```
FINN_ROOT             (your repository)
FINN_BUILD_DIR        (where to put temporary files - important for development)
FINN_DEPS             (your dependency location)
NUM_DEFAULT_WORKERS   (number of workers used for parallel transformations)
VIVADO_PATH           (path to your vivado directory - such as .../Vivado/2023.1) 
VITIS_PATH            (same as above but for vitis)
HLS_PATH              (same as above but for vitis_hls)
VERILATOR_ROOT        (path to your verilator directory - if you used the defaults this is likely ~/.finn/deps/verilator) 
```

For testing and development we would recommend something like `FINN_BUILD_DIR=/tmp/FINN_TEST_BUILD_DIR`, since you will want to delete this directory regularly before it gets too large.


- You need to call `finn deps update` atleast once manually for the same reason
- You need to configure VS Code's testing extension to use pytest. Use the integrated wizard for this. Keep in mind that in this setup, the settings in `.vscode/settings.json` will _overwrite_ your `pyproject.toml` testing settings. If you want to push a change to the testing behaviour, you have to adjust this in both files. 
- To discover doctests, add the source directory as an argument to your pytest call in `.vscode/settings.json`
- You can use VS Code's built-in debugger, both freely and for tests. Simply configure `launch.json` as seen in the documentation. With this example configuration you can simply run any `finn` command with all debugger features (If you have selected your poetry environment's interpreter):

```JSON
        {
            "name": "Python Debugger: Run FINN",
            "type": "debugpy",
            "request": "launch",
            "program": "${workspaceFolder}/run_finn.py",
            "console": "integratedTerminal",
            "args": "${command:pickArgs}",
            "subProcess": true
        }
```