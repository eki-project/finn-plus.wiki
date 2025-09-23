# 📦 finn.interface.interface\_globals

---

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

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*