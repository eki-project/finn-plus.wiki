# 📦 finn.interface.interface\_utils

---

<a id="finn.interface.interface_utils.error"></a>

#### error

```python
def error(msg: str) -> None
```

Print an error

<a id="finn.interface.interface_utils.warning"></a>

#### warning

```python
def warning(msg: str) -> None
```

Print a warning

<a id="finn.interface.interface_utils.status"></a>

#### status

```python
def status(msg: str) -> None
```

Print a status message

<a id="finn.interface.interface_utils.success"></a>

#### success

```python
def success(msg: str) -> None
```

Print a success message

<a id="finn.interface.interface_utils.debug"></a>

#### debug

```python
def debug(msg: str) -> None
```

Print a debug message. Only done when the flag is set

<a id="finn.interface.interface_utils.assert_path_valid"></a>

#### assert\_path\_valid

```python
def assert_path_valid(p: Path) -> None
```

Check if the path exists, if not print an error message and exit with an error code

<a id="finn.interface.interface_utils.set_synthesis_tools_paths"></a>

#### set\_synthesis\_tools\_paths

```python
def set_synthesis_tools_paths() -> None
```

Check that all synthesis tools can be found. If not, give a warning.

<a id="finn.interface.interface_utils.resolve_build_dir"></a>

#### resolve\_build\_dir

```python
def resolve_build_dir(flow_config: Path,
                      build_dir: Path | None,
                      settings: dict,
                      is_test_run: bool = False) -> Path | None
```

Resolve the build dir. By default this should return FINN_TMP next to the flow config.
Priority is command line argument > Environment variable > Settings Default > Fixed default.
If the given path is relative and found in the envvar or settings file,
add it to the flow_config_path

<a id="finn.interface.interface_utils.resolve_deps_path"></a>

#### resolve\_deps\_path

```python
def resolve_deps_path(deps: Path | None, settings: dict) -> Path | None
```

Try to resolve the dependency path. If none is valid, return None. If the path is relative,
and not given by command line, append it to the FINN directory.
Priority is command line argument > Environment variable > Settings Default > Fixed default

<a id="finn.interface.interface_utils.resolve_num_workers"></a>

#### resolve\_num\_workers

```python
def resolve_num_workers(num: int, settings: dict) -> int
```

Resolve the number of workers to use. Uses 75% of cores available as default fallback

<a id="finn.interface.interface_utils.read_yaml"></a>

#### read\_yaml

```python
def read_yaml(p: Path) -> dict | None
```

Read a yaml file and return its contents. If the file does not exist, return None

<a id="finn.interface.interface_utils.write_yaml"></a>

#### write\_yaml

```python
def write_yaml(data: dict, p: Path) -> bool
```

Try writing the given data to a yaml file. If this fails, return false otherwise
true

<a id="finn.interface.interface_globals"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*