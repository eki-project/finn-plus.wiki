# 📦 finn.util.hls

---

<a id="finn.util.hls.CallHLS"></a>

## CallHLS Objects

```python
class CallHLS()
```

Call vitis_hls to run HLS build tcl scripts.

<a id="finn.util.hls.CallHLS.append_tcl"></a>

#### append\_tcl

```python
def append_tcl(tcl_script)
```

Sets the tcl script to be executed.

<a id="finn.util.hls.CallHLS.set_ipgen_path"></a>

#### set\_ipgen\_path

```python
def set_ipgen_path(path)
```

Sets member variable ipgen_path to given path.

<a id="finn.util.hls.CallHLS.build"></a>

#### build

```python
def build(code_gen_dir)
```

Builds the bash script with given parameters and saves it in given folder.
To guarantee the generation in the correct folder the bash script contains a
cd command.

<a id="finn.util"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*