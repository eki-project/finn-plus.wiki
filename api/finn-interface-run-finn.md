# 📦 finn.interface.run\_finn

---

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