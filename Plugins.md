Plugins are utilities that can be added to RescueBox to extend its functionality. 
Each plugin is a Python package that can be installed using `poetry`.
Plugins can be developed using the fastapi framework and are typically installed via poetry.

See [Typer](https://typer.tiangolo.com/) for more information.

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
        app-info.md
        main.py
    tests/
        test_main.py
```

In the `main.py` file, add the CLI application code using Typer. 

refer the rb-audio-transcription sample plugin implementation. <br />

### Create a new plugin : <br />

Add APP_NAME=`your-app-name` to the server file. Example: `APP_NAME = "audio"`. <br />
* instantiate the MLService for this plugin , plugin must call add_app_metadata() and add_ml_service()

ml_service = MLService(APP_NAME)


* Define new functions:
    * ml_service.add_app_metadata() , pass in dict of plugin metadata : author, name ,plugin_name, version, info
     must create a plugin doc "app-info.md" along side main.py and pass as "info" , this is used by UI to show details about the plugin. <br />

    * inputs_cli_parser - takes in a list of arguments (passing in through the cli) and returns the input (first parameter to your ML function) to the ML function.

    * parameters_cli_parser (OPTIONAL - only if you have parameters to your ML function) - takes in a list of arguments (passing in through the cli) and returns the parameters (second parameter to your ML function) to the ML function.
    * There is at least one task_schema and one run task in a plugin. <br />
    * task_schema_func - returns a TaskSchema object. this is a list of inputs and optional parameters. Each input is a pydantic model object defined in models.py : like a file , text or directory.
     output path to a directory or file-name is also an input . 

    * ml_function - the plugin method will process the inputs, write the outputs and return a ResponseBody.

    * the inputs to this task is a TypedDict composed of Dir or File or Text pydantic objects , consider a filter class to help validate the inputs are expected , example given directory has mp3 file types.

   * ml_service.add_ml_service() will define the functions for this plugin. if there is more than one set of tasks , define order to sequence the workflow for each task.


f. example of a run task implementation: <br />
```
server.add_app_metadata(
    name="Image DeepFake Detector",
    author="UMass Rescue",
    version="2.0.0",
    info=app_info,
    plugin_name=APP_NAME,
)

server.add_ml_service(
    rule="/predict",
    ml_function=give_prediction,
    inputs_cli_parser=typer.Argument(
        parser=cli_parser,
        help="Provide the input dataset directory and output file path.",
    ),
    parameters_cli_parser=typer.Argument(
        parser=param_parser,
        help="Comma-separated list of models to use (e.g., 'xx_model.onnx').",
    ),
    short_title="DeepFake Detection",
    order=0,
    task_schema_func=create_transform_case_task_schema,
)
```

See the [Typer documentation](https://typer.tiangolo.com/) for more information. <br />
See the [Fastapi documentation](https://fastapi.tiangolo.com/) for more information. <br />
See FAQ.  <br />

## Add a new command to the root level RescueBox poetry configuration:

Add the plugin package to the `pyproject.toml` file in the root `RescueBox` directory.

```toml
rb-<plugin-name> = { path = "src/rb-<plugin-name>" develop = true }
```

Add the plugin package to the main CLI application in `rescuebox/plugins/__init__.py`.

```python
from rb_audio_transcription.main import app as rb_audio_transcription_app 

## Add plugin app, cli name, and Full App name
RescueBoxPlugin(rb_audio_transcription_app, "audio", "Audio transcription library"),
```
## Add tests for your plugin, refer sample audio plugin tests

[test.py](https://github.com/UMass-Rescue/RescueBox/blob/main/src/rb-audio-transcription/tests/test_main.py) <br />

from typer.testing import CliRunner <br />
from fastapi.testclient import TestClient <br />
using these package features implement calls to the 4 plugin functions. Add positive and negative tests. <br />


## FAQ:
1 how do I add a new plugin or model server to this repo ? <br />
  refer to above "Create a new plugin" , folder structure and sample plugin "audio-transcription" source code

2 what are the important todo  items to write a plugin ? <br />
  refer the "Create a new plugin" steps and sample plugin "rb-audio-transcription" 
  [main.py](https://github.com/UMass-Rescue/RescueBox/blob/main/src/rb-audio-transcription/rb_audio_transcription/main.py) <br />

  
3 why are these function calls like app_metadata and task_schema needed ? <br />
these are GET calls to integrate with rescuebox desktop UI.<br />

4 how do i know my plugin is ready to work with rescuebox ?<br />
for CLI only usage make sure [main.py](https://github.com/UMass-Rescue/RescueBox/blob/main/src/rb-audio-transcription/rb_audio_transcription/main.py)  has a function like in sample "rb-audio-transcription" transcribe()  that works <br />

for API refer the "rb-audio-transcription" [tests](https://github.com/UMass-Rescue/RescueBox/tree/main/src/rb-audio-transcription/tests) . All of the main.py test functions must PASS. <br />

4 what is Onboarding instructions for ?
 to start a standalone fastapi server on port 8000, and test rest-calls with either desktop client or curl

5 how do i test with rescuebox desktop UI ?
  Install [desktop](https://github.com/UMass-Rescue/RescueBox/tree/main/RescueBox-Desktop) 
 and follow the README.md. refer to these [screenshots](https://umass-my.sharepoint.com/:b:/r/personal/jaikumar_umass_edu/Documents/rescuebox-2.0.pdf?csf=1&web=1&e=gkSZz0)


### Not currently implemented: <br />
If the plugin is experimental, add it to the `experimental_plugins` list in `rescuebox/plugins.py`.



