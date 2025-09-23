# 📦 finn.builder.build\_dataflow

---

<a id="finn.builder.build_dataflow.PrintLogger"></a>

## PrintLogger Objects

```python
class PrintLogger(object)
```

Create a custom stream handler that writes to both the console and the log file.

<a id="finn.builder.build_dataflow.build_dataflow_cfg"></a>

#### build\_dataflow\_cfg

```python
def build_dataflow_cfg(model_filename, cfg: DataflowBuildConfig)
```

Best-effort build a dataflow accelerator using the given configuration.

**Arguments**:

- `model_filename`: ONNX model filename to build
- `cfg`: Build configuration

<a id="finn.builder.build_dataflow.build_dataflow_directory"></a>

#### build\_dataflow\_directory

```python
def build_dataflow_directory(path_to_cfg_dir: str)
```

Best-effort build a dataflow accelerator from the specified directory.

**Arguments**:

- `path_to_cfg_dir`: Directory containing the model and build config
The specified directory path_to_cfg_dir must contain the following files:

* model.onnx : ONNX model to be converted to dataflow accelerator
* dataflow_build_config.json : JSON file with build configuration

<a id="finn.builder.build_dataflow.main"></a>

#### main

```python
def main()
```

Entry point for dataflow builds. Invokes `build_dataflow_directory` using
command line arguments

<a id="finn.builder.custom_step_library.transformer"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*