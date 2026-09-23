This page contains the complete API reference for all modules in the `finn.xsi` package.

## Table of Contents

- [finn.xsi](#finnxsi)
- [finn.xsi.setup](#finnxsisetup)

---

## finn.xsi

FINN XSI (Xilinx Simulation Interface) support module.

This module provides utilities for RTL simulation support via finn_xsi.
The finn_xsi extension must be built separately using the setup command.

Importing this module is always safe: it never touches FINN settings or the
filesystem, so it can be imported from any process (including
multiprocessing.Pool workers spawned with the "forkserver"/"spawn" start
methods) without FINN having been booted there.

The actual availability check (and Vivado-version-triggered rebuild) only
happens when ensure_available() is called explicitly. FINN's boot sequence
does this once, early: run_finn.py's prepare_finn() for the CLI, and
tests/conftest.py's pytest_configure() for pytest runs. Both happen before
any parallel work (multiprocessing.Pool / pytest-xdist workers) is
dispatched, so the build is never raced.

Usage:
    from finn import xsi
    xsi.ensure_available()
    if xsi.is_available():
        ...

<a id="finn.xsi.is_available"></a>

#### is\_available

```python
def is_available() -> bool
```

Check if XSI (RTL simulation) support is available.

**Returns**:

- `bool` - True if finn_xsi can be imported, False otherwise

<a id="finn.xsi.ensure_available"></a>

#### ensure\_available

```python
def ensure_available() -> bool
```

Verify (and if needed, build/rebuild) XSI for the currently loaded Vivado version.

This is the intended entry point for FINN's boot sequence: call this once,
early, before any parallel work (multiprocessing.Pool / pytest-xdist workers)
is dispatched. Merely importing this module never triggers this implicitly -
see the module docstring.

**Returns**:

- `bool` - True if XSI is available.
  

**Raises**:

- `FINNUserError` - if XSI could not be made available.

<a id="finn.xsi.__getattr__"></a>

#### \_\_getattr\_\_

```python
def __getattr__(name: str) -> Any
```

Lazy safety net for the names normally bound by ensure_available()/_load_modules().

Normal FINN flows call ensure_available() once at boot (see run_finn.py's
prepare_finn() and tests/conftest.py's pytest_configure()), at which point
these names become plain module attributes and this hook is never consulted
again. It exists for ad hoc scripts/REPL usage that import finn.xsi without
going through FINN's usual startup path.

<a id="finn.custom_op.fpgadataflow.replicate_stream"></a>

---

## finn.xsi.setup

Setup script for FINN XSI (RTL simulation) support.

This script builds and configures the finn_xsi C++ extension module
required for RTL simulation in FINN.

Usage:
    python -m finn.xsi.setup [options]

Options:
    --force    Force rebuild even if already built
    --clean    Clean build artifacts
    --check    Only check if build is needed

<a id="finn.xsi.setup.get_build_paths"></a>

#### get\_build\_paths

```python
def get_build_paths() -> Tuple[List[str], str, List[str]]
```

Get include paths and compiler for building the extension.

**Returns**:

  Tuple of (include_dirs, compiler, extra_compile_args)

<a id="finn.xsi.setup.check_prerequisites"></a>

#### check\_prerequisites

```python
def check_prerequisites() -> List[str]
```

Check if required tools are available.

<a id="finn.xsi.setup.build_xsi"></a>

#### build\_xsi

```python
def build_xsi(force: bool = False, verbose: bool = True) -> bool
```

Build the finn_xsi extension module using direct g++ compilation.

**Arguments**:

- `force` - Force rebuild even if already built
- `verbose` - Print build output
  

**Returns**:

- `bool` - True if build successful

<a id="finn.xsi.setup.verify_installation"></a>

#### verify\_installation

```python
def verify_installation() -> bool
```

Verify that finn_xsi can be imported and works.

<a id="finn.xsi.setup.clean_build"></a>

#### clean\_build

```python
def clean_build() -> bool
```

Clean build artifacts.

<a id="finn.xsi.setup.main"></a>

#### main

```python
def main() -> int
```

Main setup function.

<a id="finn.xsi"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*