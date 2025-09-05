Make sure you have Python, git, make, cmake and the synthesis tools (optional) set up and ready.

## Installation for normal use
### Pip
> [!CAUTION]
> We __strongly__ suggest installing FINN+ in a virtual environment, since FINN will pull _a lot_ of dependencies at specific versions, which might otherwise pollute your global Python installation. 

Simply run
```
pip install finn-plus
```
in your active environment. Afterwards you can get started to build your model:
```
finn build cfg.yaml model.onnx
```

### Poetry
Simply clone this repository to a location of your choice. We assume you have Poetry installed. If not, install it now. Keep in mind that the Python version for your Poetry tool doesn't need to be the same as for FINN itself. For detailed installation instructions and recommendations, check the [Poetry Installation Guide](https://python-poetry.org/docs/#installation). If you get errors regarding wrong fields in your `pyproject.toml` or have issues installing the dynamic versioning plugin for Poetry, your version might be outdated. 

At the beginning, jump into your cloned repository and execute:

```
poetry install
```

This will download and install all Python-Packages into a virtual environment managed by Poetry. You now have to decide on whether you want to build a package to for example install it globally on your system or if you want to keep this repository and call `finn` through Poetrys environment.

#### Using FINN through Poetry
In this case, you have two choices on how to run FINN. One way is to simply prefix your commands like this:

```
finn config list

# becomes

poetry run python3 run_finn.py config list
```
If this is too long, you can also find out where your Poetry environment is located (for example, with `poetry env info`) and source it. You can for example also source it in your bashrc, so that it is always available.

#### Building a Package
If you want to install FINN+ somewhere else or globally, simply run 

```
poetry build
```

and use the wheel or sdist produced in `/dist`.

### After the setup
If you plan to use FINN+ like a normal tool on your everyday device, you can leave everything to their defaults. If you want to configure FINN+, check out the [Settings](Settings) page.

## For Development Use
For development installation instructions, see the [Development Guide](Development#installation-for-development-use).