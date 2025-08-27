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
If you plan to use FINN+ like a normal tool on your everyday device, you can leave everything to their defaults. If you want to configure FINN+, check out the [configuration wiki page](https://github.com/eki-project/finn-plus/wiki/Configuration).

## Installation for development use
Just as for normal use, you once have to install all packages into the Poetry environment. __Consider setting your Poetry cache directory somewhere else than the default if you have limited space!__

```
poetry install
```

We would now recommend sourcing the environment. Usually, it's location can be found out by running `poetry env info`. If you have issues here, please check out the Poetry documentation.
Now that the environment is sourced, we can start. Firstly, in your IDE of choice (for example VS Code), select the interpreter from the environment for your workspace. This will ensure you get the correct hints and autocompletes.
If you ever need to edit another package as part of your development, simply change the package to editable in the `pyproject.toml`. Further information is again found in the Poetry documentation.

You can also configure the testing to work in your IDE. Assuming you are in VS Code, simply click the testing icon on the sidebar and go through the short setup. Afterward you must create an environment file that contains the environment variables that FINN+ normally sets when run. Since we run the tests without going through `run_finn.py` we need to do this manually. You can also implement a session wide fixture in pytest to automatically do this, but for now we have decided to leave this out. _It might be patched in the future._

Before running FINN+ for the first time, we recommend running 

```
finn config create .
```

to create a template config in your cloned FINN+ repository. In this configuration set:

```YAML
FINN_DEPS: ./deps
```

This will place all dependencies local to your FINN+ repository. This way, your entire configuration stays together in one place, enabling you to work on multiple FINN versions at the same time. If you don't plan on changing the dependencies, you can of course also leave this to the default value so that you only have to keep one dependency directory (which can get quite large) that is shared among multiple FINN versions.
If you also want your temporary build files to stay local to your repository too, pass the __absolute__ path into your `settings.yaml` as well:

```YAML
FINN_BUILD_DIR: <path>
```

For more information about the configuration, check the [configuration wiki page](https://github.com/eki-project/finn-plus/wiki/Configuration). You can now start `finn` using 

```
finn run build.py

# or

finn build cfg.yaml model.onnx
```