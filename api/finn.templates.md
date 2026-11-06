This page contains the complete API reference for all modules in the `finn.templates` package.

## Table of Contents

- [finn.templates](#finntemplates)
- [finn.templates.mpi\_scripts.get\_free\_ports](#finntemplatesmpi_scriptsget_free_ports)
- [finn.templates.mpi\_scripts.mpi\_run\_script](#finntemplatesmpi_scriptsmpi_run_script)

---

## finn.templates

Templates module initialization.

<a id="finn.templates.get_templates_folder"></a>

#### get\_templates\_folder

```python
def get_templates_folder() -> Path
```

Return the Path to the finn/templates/ folder.

<a id="finn.templates.load_codegen_template"></a>

#### load\_codegen\_template

```python
@cache
def load_codegen_template(name: str) -> str
```

Return the contents of a code-generation template from ``templates/codegen/``.

These files hold the HLS/RTL scaffolding that the fpgadataflow backends fill
in by substituting ``$PLACEHOLDER$`` markers, so they are returned verbatim.
Each file is read once per process; the templates ship with the package and
do not change at runtime.

**Arguments**:

- `name` - File name inside ``templates/codegen/`` (e.g. ``hls_ipgen.tcl``).
  

**Returns**:

  The template text, unmodified.

<a id="finn.templates.get_jinja_environment"></a>

#### get\_jinja\_environment

```python
def get_jinja_environment(*args, **kwargs) -> jinja2.Environment
```

Return a jinja2 templating environment with a loader prepared for this template
directory.

<a id="finn.analysis.fpgadataflow.op_and_param_counts"></a>

---

## finn.templates.mpi\_scripts.get\_free\_ports

Find a configurable number of unused TCP ports within a given range.
Always prints JSON.

**Example**:

  python find_unused_ports.py --start 8000 --end 9000 --count 5

<a id="finn.templates.mpi_scripts.get_free_ports.is_port_free"></a>

#### is\_port\_free

```python
def is_port_free(port: int, host: str = "0.0.0.0") -> bool
```

Return True if TCP port can be bound on host.

<a id="finn.templates.mpi_scripts.get_free_ports.find_unused_ports"></a>

#### find\_unused\_ports

```python
def find_unused_ports(start: int,
                      end: int,
                      count: int,
                      host: str = "0.0.0.0") -> list[int]
```

Return a list of unused TCP ports within the given range.

<a id="finn.templates.mpi_scripts.get_free_ports.emit"></a>

#### emit

```python
def emit(payload: dict, exit_code: int = 0) -> None
```

Emit JSON payload to stdout and exit with the given code.

<a id="finn.templates.mpi_scripts.get_free_ports.main"></a>

#### main

```python
def main() -> None
```

Main entry point for the script.

<a id="finn.templates.mpi_scripts.mpi_run_script"></a>

---

## finn.templates.mpi\_scripts.mpi\_run\_script

Launch a per-rank binary/port assignment based on hostname and local MPI rank.

Expected mapping JSON format:

{
  "nodeA": [[5000, "/path/bin0"], [5001, "/path/bin1"]],
  "nodeB": [[6000, "/path/bin0"], [6001, "/path/bin1"]]
}

Selection rules:
1. Determine local host name.
2. Resolve it to a mapping key (exact match, then short-name match).
3. Determine local MPI rank on node.
4. Select mapping[host_key][local_rank] -> [port, binary].
5. execv(binary, [binary, "--socket-host", "0.0.0.0", "--socket-port", "<port>"]).

<a id="finn.templates.mpi_scripts.mpi_run_script.get_local_rank"></a>

#### get\_local\_rank

```python
def get_local_rank() -> int
```

Return the local rank (rank index within the current node).

Reads one of:
- OMPI_COMM_WORLD_LOCAL_RANK (Open MPI)
- MPI_LOCALRANKID (MPICH/Intel MPI Hydra)
- SLURM_LOCALID (Slurm)

**Raises**:

- `RuntimeError` - If no supported local-rank environment variable is set.

<a id="finn.templates.mpi_scripts.mpi_run_script.short_hostname"></a>

#### short\_hostname

```python
def short_hostname(name: str) -> str
```

Return hostname without domain suffix.

<a id="finn.templates.mpi_scripts.mpi_run_script.resolve_host_key"></a>

#### resolve\_host\_key

```python
def resolve_host_key(mapping: dict[str, Any]) -> str
```

Resolve current machine hostname to a key in the mapping.

Matching strategy:
1) Exact match against candidates:
socket.gethostname(), socket.getfqdn(), HOSTNAME env,
and their short-host variants.
2) Short-name match against mapping keys.

socket.gethostname()/getfqdn() are direct syscalls and are tried first, since under
mpirun, environment variables from the launching process are forwarded to remote
ranks by default: HOSTNAME env can be stale on a rank running on a different host
than the launcher, matching the wrong key in the mapping. It is kept as a last-resort
fallback for environments where the syscalls don't return a usable name.

**Arguments**:

- `mapping` - Loaded mapping JSON object.
  

**Returns**:

  Mapping key corresponding to the current host.
  

**Raises**:

- `RuntimeError` - If no host key can be resolved.

<a id="finn.templates.mpi_scripts.mpi_run_script.parse_entry"></a>

#### parse\_entry

```python
def parse_entry(entry: Any, host_key: str,
                local_rank: int) -> tuple[int, Path]
```

Parse and validate a single mapping entry of form [port, binary].

**Arguments**:

- `entry` - The raw mapping entry.
- `host_key` - Resolved hostname key (for error messages).
- `local_rank` - Local rank index (for error messages).
  

**Returns**:

  Tuple of (port, binary_path).
  

**Raises**:

- `RuntimeError` - If entry is malformed.

<a id="finn.templates.mpi_scripts.mpi_run_script.load_mapping"></a>

#### load\_mapping

```python
def load_mapping(mapping_path: Path) -> dict[str, Any]
```

Load hostname -> [[port, bin], ...] mapping from JSON file.

<a id="finn.templates.mpi_scripts.mpi_run_script.main"></a>

#### main

```python
def main(argv: list[str]) -> int
```

Program entrypoint.

**Arguments**:

- `argv` - Command-line arguments (typically sys.argv).
  

**Returns**:

  Process exit code (only returned on argument/validation failure paths).
  On success, this function does not return because os.execv replaces process.

<a id="finn.templates"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*