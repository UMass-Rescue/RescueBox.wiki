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

### key points : <br />

a. GET calls to implement in a plugin. <br />
Must implement the following **three @app.command() functions** : API_APPMETDATA , API_ROUTES, TASK_SCHEMA GET calls for the Desktop UI integration <br />

b. POST calls to implement in a plugin. <br />
Must implement the **Run Task** POST call to run the model operation. **this is user defined**. <br />
There is at least one task_schema and one run task in a plugin. <br />
Some plugins have two or more run task and task_schema for example: <br />
 upload_images run task + upload_task_schema and <br />
 find_match run task + match_task_schema <br />

c. run_task POST call specified in routes must have the corresponding function that does the main operation to run the model in your plugin <br />
   eg: function "transribe()" takes the inputs & parameters and returns either the result-text  <br />


c. must create a plugin doc "app-info.md" file along side main.py, this is used by UI to show details about the plugin. <br />

      
d.   CLI : the inputs typer.Argument  callback **cli_inputs_parser()** function that converts strings to pydantic objects. <br />

e.   API : the Annotated inputs specifies a Depends function **validate_inputs()** to check if dir has valid files.
 Note: fastapi provided pydantic object validation, namely: given path is valid. the Depends function is used for additional filtering. <br />

f. example of a run task implementation: <br />
```
def transcribe(
    inputs: Annotated[
        DirInputs,
        typer.Argument(parser=cli_inputs_parser, help="input directory path"),
        Body(embed=True), Depends(validate_inputs)
    ],
    parameters: Annotated[
        FileParameters,
        typer.Argument(parser=cli_params_parser, help="input params range and value "),
        Body(embed=True),
    ] = None,
) -> ResponseBody:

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
  refer to above "Create a new plugin" , folder structure and sample plugin "rb-audio-transcription" code

2 what are the important todo  items to write a plugin ? <br />
  refer the "key points above" and sample plugin "rb-audio-transcription" 
  [main.py](https://github.com/UMass-Rescue/RescueBox/blob/main/src/rb-audio-transcription/rb_audio_transcription/main.py) <br />

  
3 why are these function calls like app_metadata , routes and task_schema needed ? <br />
these are GET calls to integrate with rescuebox desktop UI.<br />
for CLI only use case the task function directly in the command line is the only thing needed<br />

4 how do i know my plugin is ready to work with rescuebox ?<br />
for CLI only usage make sure [main.py](https://github.com/UMass-Rescue/RescueBox/blob/main/src/rb-audio-transcription/rb_audio_transcription/main.py)  has a function like in sample "rb-audio-transcription" transcribe()  that works <br />

for API refer the "rb-audio-transcription" [tests](https://github.com/UMass-Rescue/RescueBox/tree/main/src/rb-audio-transcription/tests) . All 4 of the main.py functions must PASS. <br />

4 what is Onboarding instructions for ?
 to start a standalone fastapi server on port 8000, and test rest-calls with either desktop client or curl

5 how do i test with rescuebox desktop UI ?
  Install [desktop](https://github.com/UMass-Rescue/RescueBox-Desktop/releases/tag/v0.3.10) 
 and  refer to these [screenshots](https://umass-my.sharepoint.com/:b:/g/personal/jaikumar_umass_edu/EZviiTTwHopAmEBeF8MN7xIBn1sywCsH2reEzES_Dl3LEw?e=6R4LnD)


### Not currently implemented: <br />
If the plugin is experimental, add it to the `experimental_plugins` list in `rescuebox/plugins.py`.



