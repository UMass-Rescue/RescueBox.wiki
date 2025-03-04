# IN Progress **


## `typer cli`
clone rescuebox repo. assume poetry is setup ok. <br />

poetry run typer rb_audio_transcription.main run --help <br />

Commands --- <br />
_app_metadata   return app_metadata   <br />_
_routes         return routes        <br />_
_task_schema    return task schema   <br />_
_transcribe     Transcribe audio file <br />_

poetry run typer rb_audio_transcription.main run routes <br />

[{'task_schema': '/audio/task_schema', 'run_task': '/audio/transcribe', 'short_title': 'audio transcribe', 'order': 0}] <br />

## `rescuebox exe quick start`

**Build exe**:

* refer rescuebox.spec for **pre-requisite dependencies** : binaries and data files for python packages

```console
$ poetry run pyinstaller rescuebox.spec
```

**Usage**:

```console
$ dist\rescuebox\**rescuebox.exe** audio --help
```

* `app_metadata`:   return app_metadata
* `routes`:         return routes
* `task_schema`     return task schema 
* `transcribe`      Transcribe audio file from given folder

```console
$ dist\rescuebox\**rescuebox.exe audio app_metadata** : should return dict of plugin metadata
```
```console
$ dist\rescuebox\**rescuebox.exe audio transcribe src\rb-audio-transcription\tests** : transcribe files in folder
```

**Detailed Usage of rescuebox.exe**:

```console
$ rescuebox [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--install-completion`: Install completion for the current shell.
* `--show-completion`: Show completion for the current shell, to copy it or customize the installation.
* `--help`: Show this message and exit.

**Commands**:

* `docs`
* `fs`
* `manage`

## `rescuebox docs`

**Usage**:

```console
$ rescuebox docs [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `ask`: Ask a question against the docs
* `open`: Open docs in the browser

### `rescuebox docs ask`

Ask a question against the docs

**Usage**:

```console
$ rescuebox docs ask [OPTIONS] QUESTION
```

**Arguments**:

* `QUESTION`: Ask a question against the docs  [required]

**Options**:

* `--help`: Show this message and exit.

### `rescuebox docs open`

Open docs in the browser

**Usage**:

```console
$ rescuebox docs open [OPTIONS]
```

**Options**:

* `--help`: Show this message and exit.

## `rescuebox fs`

**Usage**:

```console
$ rescuebox fs [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `list-files`: List files in a directory
* `ls`: List files in a directory
* `open`: Open a file
* `open-file`: Open a file

### `rescuebox fs list-files`

List files in a directory

**Usage**:

```console
$ rescuebox fs list-files [OPTIONS] PATH
```

**Arguments**:

* `PATH`: The path to list files from  [required]

**Options**:

* `--help`: Show this message and exit.

### `rescuebox fs ls`

List files in a directory

**Usage**:

```console
$ rescuebox fs ls [OPTIONS] PATH
```

**Arguments**:

* `PATH`: The path to list files from  [required]

**Options**:

* `--help`: Show this message and exit.

### `rescuebox fs open`

Open a file

**Usage**:

```console
$ rescuebox fs open [OPTIONS] PATH
```

**Arguments**:

* `PATH`: The path to open  [required]

**Options**:

* `--help`: Show this message and exit.

### `rescuebox fs open-file`

Open a file

**Usage**:

```console
$ rescuebox fs open-file [OPTIONS] PATH
```

**Arguments**:

* `PATH`: The path to open  [required]

**Options**:

* `--help`: Show this message and exit.

## `rescuebox manage`

**Usage**:

```console
$ rescuebox manage [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `info`
* `list-experimental-plugins`
* `list-plugins`
* `ollama-check`
* `ollama-site`

### `rescuebox manage info`

**Usage**:

```console
$ rescuebox manage info [OPTIONS]
```

**Options**:

* `--help`: Show this message and exit.

### `rescuebox manage list-experimental-plugins`

**Usage**:

```console
$ rescuebox manage list-experimental-plugins [OPTIONS]
```

**Options**:

* `--help`: Show this message and exit.

### `rescuebox manage list-plugins`

**Usage**:

```console
$ rescuebox manage list-plugins [OPTIONS]
```

**Options**:

* `--help`: Show this message and exit.

### `rescuebox manage ollama-check`

**Usage**:

```console
$ rescuebox manage ollama-check [OPTIONS]
```

**Options**:

* `--help`: Show this message and exit.

### `rescuebox manage ollama-site`

**Usage**:

```console
$ rescuebox manage ollama-site [OPTIONS]
```

**Options**:

* `--help`: Show this message and exit.
