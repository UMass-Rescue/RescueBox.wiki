# Plugins

Plugins are tools that can be added to RescueBox to extend its functionality. Each plugin is a Python package that can be installed using `pip` and is its own Typer CLI application. See [Typer](https://typer.tiangolo.com/) for more information.

To create a new plugin, use the following steps:

## Create a new plugin

Create a new directory for the plugin.

```bash
mkdir src/rb-<plugin-name>
```

Initialize a new poetry project.

```bash
cd src/rb-<plugin-name>
poetry init
```

Dependencies are managed using Poetry and locked by the root `pyproject.toml` file. In each plugin `pyproject.toml`, add the dependencies to the `[tool.poetry.dependencies]` section but do not lock the version.

Add the following section to the `pyproject.toml` file to create a CLI entrypoint:

```toml
[tool.poetry.scripts]
rb-<plugin-name> = "rb_<plugin-name>.main:app"
```

Use the following directory structure:

```
src/rb-<plugin-name>/
    pyproject.toml
    README.md
    rb_<plugin-name>/
        __init__.py
        main.py
    tests/
        test_main.py
```

In the `main.py` file, add the CLI application code using Typer. See the [Typer documentation](https://typer.tiangolo.com/) for more information.

## Add a new command to the root level RescueBox CLI

Add the plugin package to the `pyproject.toml` file in the root `RescueBox` directory.

```toml
rb-<plugin-name> = { path = "src/rb-<plugin-name>" }
```

Add the plugin package to the main CLI application in `rescuebox/plugins.py`.

```python
from rb_file_utils.main import app as rb_file_utils_app

# Add plugin app, cli name, and Full App name
RescueBoxPlugin(rb_file_utils_app, "docs", "Docs Utils"),
```

If the plugin is experimental, add it to the `experimental_plugins` list in `rescuebox/plugins.py`.


