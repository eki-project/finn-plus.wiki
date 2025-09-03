Migrating your existing workflow or build config from FINN is not complicated. There are two parts to adapt: The setup and the build configuration.

## The Build Configuration
Coming from FINN, you usually have a `build.py`or similarly named script, in which everything is configured: Output directory, accelerator details, etc. Likely, you create a `DataflowBuildConfig` object and run the `build_dataflow()` method on it. 

If you have a complex flow with specific pre- and post-flow tasks, you can still use FINN this way, using the `finn run <script>` option. However we recommend, to switch to the YAML / JSON based way.

> [!TIP]
> Note that we __do__ support custom steps anyways. Simply add another step to your YAML, by specifying it's module and name. It just has to be importable on the default Python import paths. Then, for example, add: `- 'custom_steps.my_very_important_step'` to your YAML.

In this case, you will start the flow with `finn build <config> <model>`. This has several advantages:
- YAML is easier to read at a glance than code
- The config can be edited/read by code outside of a FINN environment, since it doesn't need to import the file to read it
    - Generally, sharing, editing, making machine-created copies, etc. is easier in a purely text based format.
- You can use the configuration _independent_ of the model that you apply it on. This way, FINN acts more like a traditional compiler. For example, instead of having to duplicate your config, or write code to deal with this, you could just run
```bash
finn build fast_config.yaml model1.onnx &
finn build fast_config.yaml model2.onnx &
``` 
> [!TIP]
> To easily convert your existing configuration, you can simply change your build script to emit the YAML/JSON for the `DataflowBuildConfig` that you construct. Refer to the [Getting Started Guide](https://github.com/Fatal1ty/mashumaro) of the serialization library we use. `DataflowBuildConfig` implements both `DataClassYAMLMixin` and `DataClassJSONMixin`. You can then finetune your config and remove keys that are set to their default values.

You can find general information for the YAML build config [here](https://github.com/eki-project/finn-plus/wiki/Build-Configuration). All possible configurations options are documented [here](https://github.com/eki-project/finn-plus/wiki/DataflowBuildConfig-Documentation).
## The Setup
### File Structure
File organization should be almost the same. A recommended way would be something like
```
my_project
 |-- config.yaml
 |-- model.onnx
 |-- output
 |-- FINN_BUILD_DIR
```
where `output` is generated/named in your `config.yaml`, `FINN_BUILD_DIR` created by FINN, and `finn` itself is either installed via pip in some environment, or placed somewhere else. 

> [!TIP]
> For more information on how to configure where for example `FINN_BUILD_DIR` is placed, visit our [Configuration](Configuration-and-Running) wiki page!

### FINN Configuration
FINN is configured through a number of environment variables. By transitioning to FINN+, some of them were renamed or deleted, and some new ones created and some moved to the new `settings.yaml` file:

> [!CAUTION]
> Table is work in progress!

| FINN          | FINN+                                	| Comment 	|
|--------------	|-----------------------------------	|--------------	|
| FINN_BUILD_DIR  	| FINN_BUILD_DIR    | Path to place generated files during a build |
| - | FINN_DEPS | Path to place non-Python dependencies | 
| - | FINN_RTLLIB, FINN_NOTEBOOKS, FINN_QNN_DATA, FINN_TESTS, ... | Paths to FINN components |
| FINN_ROOT | FINN_ROOT (__deprecated__) | Was deprecated and replaced by the custom variables for reasons related to packaging |
| FINN_SKIP_DEB_REPOS | AUTOMATIC_DEPENDENCY_UPDATES (__Settings only__, __default: True__) | Determines whether dependencies are updated before launching FINN itself |
| - | FINN_SETTINGS | Where `settings.yaml` is located. If not given, is resolved in the order specified in [Configuration](Configuration-and-Running) |
| FINN_HOST_BUILD_DIR | - | |
| FINN_XILINX_PATH, FINN_XILINX_VERSION | XILINX_VIVADO, XILINX_VIITS, XILINX_HLS | Paths to the Xilinx tools. XILINX_VIVADO etc. are made available automatically, if the tools are sourced in your environment. | 
| FINN_DOCKER_* | - | |
| FINN_SINGULARITY | - | |
| NUM_DEFAULT_WORKERS | NUM_DEFAULT_WORKERS | Variable is the same, but in FINN+, if not given, is automatically calculated to be 75% of the core count returned by Pythons `psutil` package, instead of being hardcoded to 4 |

