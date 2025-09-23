# 📦 finn.util.visualization

---

<a id="finn.util.visualization.showInNetron"></a>

#### showInNetron

```python
def showInNetron(model_filename: str,
                 localhost_url: str = None,
                 port: int = None)
```

Shows a ONNX model file in the Jupyter Notebook using Netron.

**Arguments**:

- `model_filename` (`str`): The path to the ONNX model file.
- `localhost_url` (`str, optional`): The IP address used by the Jupyter IFrame to show the model.
Defaults to localhost.
- `port` (`int, optional`): The port number used by Netron and the Jupyter IFrame to show
the ONNX model.  Defaults to 8081.

**Returns**:

`IPython.lib.display.IFrame`: The IFrame displaying the ONNX model.

<a id="finn.builder.build_dataflow_steps"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*