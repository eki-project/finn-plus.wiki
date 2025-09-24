# finn.interface - API Reference

This page contains the complete API reference for all modules in the `finn.interface` package.

## Table of Contents

- [finn.interface.interface\_globals](#finninterfaceinterfaceglobals)
- [finn.interface.interface\_utils](#finninterfaceinterfaceutils)
- [finn.interface.manage\_deps](#finninterfacemanagedeps)
- [finn.interface.manage\_tests](#finninterfacemanagetests)
- [finn.interface.run\_finn](#finninterfacerunfinn)

---

## finn.interface.interface\_globals {#finninterfaceinterfaceglobals}

<a id="finn.interface.interface_globals.set_settings"></a>

#### set\_settings

```python
def set_settings(s: dict) -> None
```

Update the global setting dict

<a id="finn.interface.interface_globals.write_settings"></a>

#### write\_settings

```python
def write_settings() -> None
```

Write settings back to the resolved path. If the path cant be resolved, simply return

<a id="finn.interface.interface_globals.get_settings"></a>

#### get\_settings

```python
def get_settings(force_update: bool = False) -> dict
```

Retrieve the settings. If you suspect that settings changed, you can force an update

<a id="finn.interface.interface_globals.settings_found"></a>

#### settings\_found

```python
def settings_found() -> bool
```

Try to resolve the settings path. If none is found, return false, else true.

<a id="finn.interface.interface_globals.skip_update_by_default"></a>

#### skip\_update\_by\_default

```python
def skip_update_by_default() -> bool
```

Return whether the dependency update should be skipped. Reads the settings for this.
Dep updates will NOT be skipped, unless specified otherwise

<a id="finn.transformation.util"></a>

---

## finn.interface.interface\_utils {#finninterfaceinterfaceutils}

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

## finn.interface.manage\_deps {#finninterfacemanagedeps}

Manage dependencies. Called by run_finn.py

<a id="finn.interface.manage_deps.check_commit"></a>

#### check\_commit

```python
def check_commit(repo: Path, commit: str) -> tuple[bool, str]
```

Return if the given repo has the correct commit and what commit it read

<a id="finn.interface.manage_deps.run_silent"></a>

#### run\_silent

```python
def run_silent(s: str,
               loc: str | None | Path,
               timeout: int | None = None) -> None
```

Run a command silently directly without shell

<a id="finn.interface.manage_deps.make_status_table"></a>

#### make\_status\_table

```python
def make_status_table(data: dict[str, tuple[str, str]]) -> Table
```

Get a dict of the form data[name] = (status, color) and convert it into a table

<a id="finn.interface.manage_deps.update_dependencies"></a>

#### update\_dependencies

```python
def update_dependencies(location: Path) -> None
```

Update dependencies at the given path. Display live status

<a id="finn.interface.interface_utils"></a>

---

## finn.interface.manage\_tests {#finninterfacemanagetests}

<a id="finn.interface.manage_tests.run_test"></a>

#### run\_test

```python
def run_test(variant: str, num_workers: str) -> None
```

Run a given test variant with the given number of workers

<a id="finn.interface"></a>

---

## finn.interface.run\_finn {#finninterfacerunfinn}

<a id="finn.interface.run_finn.prepare_finn"></a>

#### prepare\_finn

```python
def prepare_finn(deps: Path | None,
                 flow_config: Path,
                 build_dir: Path | None,
                 num_workers: int,
                 is_test_run: bool = False,
                 skip_dep_update: bool = False) -> None
```

Prepare a FINN environment by:
0. Reading all settings and environment vars
1. Updating all dependencies
2. Setting all environment vars

<a id="finn.interface.manage_deps"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*