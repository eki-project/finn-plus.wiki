This page contains the complete API reference for all modules in the `finn.interface` package.

## Table of Contents

- [finn.interface.interface\_globals](#finninterfaceinterface_globals)
- [finn.interface.interface\_utils](#finninterfaceinterface_utils)
- [finn.interface.manage\_deps](#finninterfacemanage_deps)
- [finn.interface.manage\_tests](#finninterfacemanage_tests)
- [finn.interface.run\_finn](#finninterfacerun_finn)

---

## finn.interface.interface\_globals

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

<a id="finn.interface.run_finn"></a>

---

## finn.interface.interface\_utils

Utilities for the FINN command line interface.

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

<a id="finn.interface"></a>

---

## finn.interface.manage\_deps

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

<a id="finn.benchmarking.dut.transformer"></a>

---

## finn.interface.manage\_tests

<a id="finn.interface.manage_tests.run_test"></a>

#### run\_test

```python
def run_test(variant: str, num_workers: str) -> None
```

Run a given test variant with the given number of workers

<a id="finn.interface.interface_utils"></a>

---

## finn.interface.run\_finn

FINN command-line interface.

This module provides the main CLI for FINN, including commands for building,
running, testing, and managing dependencies and configurations.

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

Prepare a FINN environment.

This function:
0. Reads all settings and environment vars
1. Updates all dependencies
2. Sets all environment vars

**Arguments**:

- `deps` - Path to dependencies
- `flow_config` - File path for context
- `build_dir` - Build directory path
- `num_workers` - Number of parallel workers
- `is_test_run` - Whether this is a test run
- `skip_dep_update` - Skip dependency update

<a id="finn.interface.run_finn.main_group"></a>

#### main\_group

```python
@click.group()
def main_group() -> None
```

FINN command-line interface main group.

<a id="finn.interface.run_finn.build"></a>

#### build

```python
@click.command(help="Build a hardware design")
@click.option("--dependency-path", "-d", default="")
@click.option("--build-path",
              "-b",
              help="Specify a build temp path of your choice",
              default="")
@click.option(
    "--num-workers",
    "-n",
    help=
    "Number of parallel workers for FINN to use. When -1, automatically use 75% of cores",
    default=-1,
    show_default=True,
)
@click.option(
    "--skip-dep-update",
    "-s",
    is_flag=True,
    help="Whether to skip the dependency update. Can be changed in settings via"
    "AUTOMATIC_DEPENDENCY_UPDATES: false",
)
@click.option(
    "--start",
    default="",
    help="If no start_step is given in the dataflow build config, "
    "this starts the flow from the given step.",
)
@click.option(
    "--stop",
    default="",
    help="If no stop_step is given in the dataflow build config, "
    "this stops the flow at the given step.",
)
@click.argument("config")
@click.argument("model")
def build(dependency_path: str, build_path: str, num_workers: int,
          skip_dep_update: bool, start: str, stop: str, config: str,
          model: str) -> None
```

Build a hardware design from a config and model.

**Arguments**:

- `dependency_path` - Path to FINN dependencies
- `build_path` - Path for build temporary files
- `num_workers` - Number of parallel workers (-1 for auto)
- `skip_dep_update` - Skip dependency update
- `start` - Starting step for the build flow
- `stop` - Stopping step for the build flow
- `config` - Path to build configuration file
- `model` - Path to model file

<a id="finn.interface.run_finn.run"></a>

#### run

```python
@click.command(help="Run a script in a FINN environment")
@click.option("--dependency-path", "-d", default="")
@click.option("--build-path",
              "-b",
              help="Specify a build temp path of your choice",
              default="")
@click.option(
    "--skip-dep-update",
    "-s",
    is_flag=True,
    help="Whether to skip the dependency update. Can be changed in settings via"
    "AUTOMATIC_DEPENDENCY_UPDATES: false",
)
@click.option(
    "--num-workers",
    "-n",
    help=
    "Number of parallel workers for FINN to use. When -1, automatically use 75% of cores",
    default=-1,
    show_default=True,
)
@click.argument("script")
def run(dependency_path: str, build_path: str, skip_dep_update: bool,
        num_workers: int, script: str) -> None
```

Run a script in a FINN environment.

**Arguments**:

- `dependency_path` - Path to FINN dependencies
- `build_path` - Path for build temporary files
- `skip_dep_update` - Skip dependency update
- `num_workers` - Number of parallel workers (-1 for auto)
- `script` - Path to script file to execute

<a id="finn.interface.run_finn.bench"></a>

#### bench

```python
@click.command(help="Run a given benchmark configuration.")
@click.option("--bench_config",
              help="Name or path of experiment configuration file",
              required=True)
@click.option("--dependency-path", "-d", default="")
@click.option("--num-workers", "-n", default=-1, show_default=True)
@click.option(
    "--build-path",
    "-b",
    help="Specify a build temp path of your choice",
    default="",
)
def bench(bench_config: str, dependency_path: str, num_workers: int,
          build_path: str) -> None
```

Run a given benchmark configuration.

**Arguments**:

- `bench_config` - Name or path of experiment configuration file
- `dependency_path` - Path to FINN dependencies
- `num_workers` - Number of parallel workers
- `build_path` - Path for build temporary files

<a id="finn.interface.run_finn.test"></a>

#### test

```python
@click.command(
    help="Run a given test. Uses /tmp/FINN_TMP as the temporary file location")
@click.option(
    "--variant",
    "-v",
    help="Which test to execute (quick, quicktest_ci, full_ci)",
    default="quick",
    show_default=True,
)
@click.option("--dependency-path", "-d", default="")
@click.option("--num-workers", "-n", default=-1, show_default=True)
@click.option("--num-test-workers", "-t", default="auto", show_default=True)
@click.option(
    "--build-path",
    "-b",
    help="Specify a build temp path of your choice",
    default="",
)
def test(variant: str, dependency_path: str, num_workers: int,
         num_test_workers: str, build_path: str) -> None
```

Run a given test variant.

**Arguments**:

- `variant` - Which test to execute (quick, quicktest_ci, full_ci)
- `dependency_path` - Path to FINN dependencies
- `num_workers` - Number of parallel workers
- `num_test_workers` - Number of test workers
- `build_path` - Path for build temporary files

<a id="finn.interface.run_finn.deps"></a>

#### deps

```python
@click.group(help="Dependency management")
def deps() -> None
```

Dependency management command group.

<a id="finn.interface.run_finn.update"></a>

#### update

```python
@click.command(help="Update or install dependencies to the given path")
@click.option(
    "--path",
    "-p",
    help="Path to install to",
    default="",
    show_default=True,
)
def update(path: str) -> None
```

Update or install dependencies to the given path.

**Arguments**:

- `path` - Path to install dependencies to

<a id="finn.interface.run_finn.config"></a>

#### config

```python
@click.group(help="Manage FINN settings")
def config() -> None
```

Manage FINN settings command group.

<a id="finn.interface.run_finn.config_list"></a>

#### config\_list

```python
@click.command("list", help="List the settings files contents")
def config_list() -> None
```

List the settings file contents.

<a id="finn.interface.run_finn.config_get"></a>

#### config\_get

```python
@click.command("get", help="Get a specific key from the settings")
@click.argument("key")
def config_get(key: str) -> None
```

Get a specific key from the settings.

**Arguments**:

- `key` - Setting key to retrieve

<a id="finn.interface.run_finn.config_set"></a>

#### config\_set

```python
@click.command("set", help="Set a key to a given value")
@click.argument("key")
@click.argument("value")
def config_set(key: str, value: str) -> None
```

Set a key to a given value.

**Arguments**:

- `key` - Setting key to set
- `value` - Value to set

<a id="finn.interface.run_finn.config_create"></a>

#### config\_create

```python
@click.command(
    "create",
    help="Create a template settings file. If one exists at the given path, "
    "its overwritten. Please enter a directory, no filename",
)
@click.argument("path", default="~/.finn/")
def config_create(path: str) -> None
```

Create a template settings file.

**Arguments**:

- `path` - Directory path where to create the settings file

<a id="finn.interface.run_finn.main"></a>

#### main

```python
def main() -> None
```

Entry point for the FINN command-line interface.

<a id="finn.interface.manage_tests"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*