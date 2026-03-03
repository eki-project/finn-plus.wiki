This page contains the complete API reference for all modules in the `finn.xsi` package.

## Table of Contents

- [finn.xsi](#finnxsi)
- [finn.xsi.setup](#finnxsisetup)

---

## finn.xsi

FINN XSI (Xilinx Simulation Interface) support module

This module provides utilities for RTL simulation support via finn_xsi.
The finn_xsi extension must be built separately using the setup command.

Usage:
    # Check if XSI support is available
    from finn import xsi
    if xsi.is_available():
        import finn_xsi.adapter

<a id="finn.xsi.is_available"></a>

#### is\_available

```python
def is_available() -> bool
```

Check if XSI (RTL simulation) support is available.

**Returns**:

- `bool` - True if finn_xsi can be imported, False otherwise

<a id="finn.xsi.__getattr__"></a>

#### \_\_getattr\_\_

```python
def __getattr__(name: str) -> Any
```

Dynamically wrap finn_xsi.adapter functions.

<a id="finn.xsi.SimEngine"></a>

## SimEngine Objects

```python
class SimEngine()
```

Wrapper for finn_xsi.sim_engine.SimEngine.

<a id="finn.xsi.SimEngine.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args, **kwargs)
```

Create a new SimEngine.

<a id="finn.xsi.SimEngine.__getattr__"></a>

#### \_\_getattr\_\_

```python
def __getattr__(name)
```

Get attribute of the given name.

<a id="finn.builder.custom_step_library.mobilenet"></a>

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