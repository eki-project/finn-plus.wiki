# 📦 finn.interface.manage\_deps

---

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

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*