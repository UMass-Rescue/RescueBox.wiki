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
        app-info.md
        main.py
    tests/
        test_main.py
```

In the `main.py` file, add the CLI application code using Typer. 

refer the rb-audio-transcription sample plugin implementation. <br />
key points : <br />
a. must implemenent the @app.command functions : API_APPMETDATA , API_ROUTES , and
    task{PLUGIN_SCHEMA_SUFFIX} --there is at least one task_schema and one run_task in a plugin . 
    some plugins have two or more example : upload_images task and find_match task.

b. run_task : specifined in routes must have the corresponding fuction that does the main task in your plugin <br />
   eg: function "transribe()" takes the inputs, parameters and returns either the result-text or
       path to ouput folder or output json.<br />

c. must create a plugin doc "app-info.md" file along side main.py, this is used by UI to show details about your plugin.<br />

   ```
   inputs: Annotated[
        FileInputs,
        typer.Argument(parser=cli_inputs_parser, help="input file path"),
        Body(embed=True), Depends(validate_inputs)
    ],
   ```
   CLI : the inputs typer.Argument provides a callback cli_inputs_parser() function that validates string input is valid plus it converts strings to pydantic objects. <br />

   API : the Annotated inputs specifies a Depends function validate_inputs() to validate that a given path or dir is valid. fastapi provided pydantic object validation.<br />



See the [Typer documentation](https://typer.tiangolo.com/) for more information. <br />
See the [Fastapi documentation](https://fastapi.tiangolo.com/) for more information. <br />
See FAQ.  <br />

## Add a new command to the root level RescueBox CLI

Add the plugin package to the `pyproject.toml` file in the root `RescueBox` directory.

```toml
rb-<plugin-name> = { path = "src/rb-<plugin-name>" develop = true }
```

Add the plugin package to the main CLI application in `rescuebox/plugins/__init__.py`.

```python
from rb_audio_transcription.main import app as rb_audio_transcription_app 

# Add plugin app, cli name, and Full App name
RescueBoxPlugin(rb_audio_transcription_app, "audio", "Audio transcription library"),
```

## FAQ:
1 how do I add a new plugin or model server to this repo ? <br />
  refer to above folder structure and sample plugin "rb-audio-transcription"

2 what are the important todo  items to write a plugin ? <br />
  refer the "key points above" and sample plugin "rb-audio-transcription" 
  [main.py](https://github.com/UMass-Rescue/RescueBox/blob/main/src/rb-audio-transcription/rb_audio_transcription/main.py) <br />

  
3 why are these fucntion calls like app_metadata , routes and task_schema needed ? <br />
note : these are GET calls to integrate with rescuebox desktop UI.<br />
for CLI only usecase  call the task fucnction directly in the command line , this is the only thing needed<br />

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



