Plugins are utilities that can be added to RescueBox to extend its functionality. 
* Each plugin is a Python package that can be installed using `poetry`.
* Plugins are developed using the fastapi framework and are typically installed via poetry.


# How to Create a RescueBox Plugin

This guide provides a step-by-step walkthrough of how to create a new plugin for the RescueBox application. We will use the `audio-transcription` and `deepfake-detection` plugins as reference examples.

## 1. Project Setup

First, you need to set up the basic structure for your new plugin. Each plugin is a self-contained Python project.

### 1.1. Directory Structure

For simple plugins, a flat structure may be sufficient. However, for more complex plugins, we recommend a more organized structure, as seen in the `face-detection-recognition` plugin. This structure separates the different components of the plugin, making it easier to maintain and scale.

```
my-new-plugin/
├── pyproject.toml
├── my_new_plugin/
│   ├── __init__.py
│   ├── main.py
│   ├── app-info.md
│   ├── models.py
│   ├── utils.py
│   └── resources/
└── tests/
    ├── __init__.py
    └── test_main.py
```

*   **`pyproject.toml`**: Defines the project metadata, dependencies, and scripts.
*   **`my_new_plugin/main.py`**: The main entry point for your plugin. It should be responsible for initializing the `MLService`, adding metadata, and defining the `typer` app.
*   **`my_new_plugin/app-info.md`**: A markdown file containing the description of your plugin.
*   **`my_new_plugin/models.py`**: Contains the Pydantic models for your plugin's onnx models.
*   **`my_new_plugin/utils.py`**: Contains any utility functions used by your plugin.
*   **`my_new_plugin/resources/`**: A directory for any additional resources, such as templates, config or other data files.
*   **`tests/test_main.py`**: This file will contain the tests for your plugin.

### 1.2. `pyproject.toml`

Your `pyproject.toml` file should define the name of your plugin, its version, and any dependencies it requires. Here is an example:

```toml
[tool.poetry]
name = "my-new-plugin"
version = "0.1.0"
description = "A new plugin for RescueBox."
authors = ["Your Name <you@example.com>"]
packages = [{include = "my_new_plugin"}]

[tool.poetry.scripts]
my-new-plugin = "my_new_plugin.main:app"

[tool.poetry.dependencies]
python = "^3.11"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

## 2. Plugin Implementation

Now, let's implement the core logic of the plugin in `my_new_plugin/main.py`.

### 2.1. Logging

It is important to have consistent logging throughout the application. To achieve this, you should use the `logging` module and configure it as follows:

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)

logger = logging.getLogger(__name__)
```

### 2.2. Initialize `MLService`

The `MLService` class from `rb.lib.ml_service` is a helper that simplifies the creation of `typer` commands and API endpoints. You should start by creating an instance of this class:

```python
from rb.lib.ml_service import MLService

APP_NAME = "my-plugin"
ml_service = MLService(APP_NAME)
```

### 2.3. Add App Metadata

Next, add metadata to your plugin. It is a best practice to load the plugin's description from the `app-info.md` file. This keeps the plugin's documentation separate from the code.

```python
from pathlib import Path

info_file_path = Path(__file__).resolve().parent / "app-info.md"
with open(info_file_path, "r", encoding="utf-8") as f:
    app_info = f.read()

ml_service.add_app_metadata(
    plugin_name=APP_NAME,
    name="My New Plugin",
    author="Your Name",
    version="0.1.0",
    info=app_info,
)
```

### 2.4. Define Input and Output Models

Using Pydantic models from `rb.api.models`, define the data structures for your plugin's inputs and outputs in your `models.py` file. This is crucial for data validation and for the frontend to generate the correct UI elements.

```python
from typing import TypedDict
from rb.api.models import DirectoryInput, FileInput

class MyPluginInputs(TypedDict):
    input_dir: DirectoryInput
    input_file: FileInput
```

### 2.5. Validate and Filter Inputs

To ensure data integrity, you can create custom Pydantic models with validation logic. By inheriting from base input models and using `@field_validator` and `@model_validator`, you can enforce specific criteria on the input data.

```python
from typing import List
from pydantic import DirectoryPath, field_validator
from rb.api.models import FileFilterDirectory

class AudioDirectory(FileFilterDirectory):
    path: DirectoryPath
    file_extensions: List[str] = [".mp3", ".wav", ".flac", ".aac"]

    @field_validator("path")
    @classmethod
    def validate_directory(cls, v):
        # ... validation logic
        return v
```

### 2.6. Create a Task Schema with Parameters

The `TaskSchema` defines the inputs and parameters for your ML task. This schema is used by the frontend to dynamically generate the UI. You can add parameters to your task by creating a `ParameterSchema` and adding it to the `parameters` list in the `TaskSchema`.

```python
from rb.api.models import (
    InputSchema,
    InputType,
    TaskSchema,
    ParameterSchema,
    EnumParameterDescriptor,
    EnumVal,
    ParameterType,
)

def create_task_schema() -> TaskSchema:
    input_schema = InputSchema(
        key="input_dir",
        label="Provide a directory",
        input_type=InputType.DIRECTORY,
    )
    parameter_schema = ParameterSchema(
        key="my_parameter",
        label="My Parameter",
        value=EnumParameterDescriptor(
            parameter_type=ParameterType.ENUM,
            enum_vals=[EnumVal(key="val1", label="Value 1")],
            default="val1",
            message_when_empty="Please select a value",
        ),
    )
    return TaskSchema(inputs=[input_schema], parameters=[parameter_schema])
```

### 2.7. Implement the Core Logic

Now, write the main function that performs the core task of your plugin. This function should take the input model and the parameters model as arguments and return a `ResponseBody` object.

```python
from typing import TypedDict
from rb.api.models import ResponseBody, TextResponse, DirectoryInput

class MyPluginInputs(TypedDict):
    input_dir: DirectoryInput

class MyPluginParameters(TypedDict):
    my_parameter: str

def my_plugin_function(inputs: MyPluginInputs, parameters: MyPluginParameters) -> ResponseBody:
    # Your plugin logic here
    return ResponseBody(root=TextResponse(value="Hello World!"))
```

### 2.8. Create a CLI Parser

To make your plugin accessible from the command line, you need to create a parser that converts the CLI arguments into the Pydantic input and parameter models you defined.

```python
import typer

def inputs_cli_parser(input_path: str) -> MyPluginInputs:
    return {"input_dir": DirectoryInput(path=input_path)}

def params_cli_parser(my_parameter: str) -> MyPluginParameters:
    return {"my_parameter": my_parameter}
```

### 2.9. Add the ML Service

Finally, use the `add_ml_service` decorator to tie everything together. This will create the `typer` command and the API endpoint for your plugin.

```python
ml_service.add_ml_service(
    rule="/my-task",
    ml_function=my_plugin_function,
    inputs_cli_parser=typer.Argument(parser=inputs_cli_parser, help="Input directory path"),
    parameters_cli_parser=typer.Argument(parser=params_cli_parser, help="My parameter"),
    task_schema_func=create_task_schema,
    short_title="My Plugin Task",
    order=0,
)
```

### 2.10. Handling Multiple Tasks

Plugins can expose multiple tasks, each with its own `task_schema` and endpoint. The `ml_service` automatically creates a `/api/routes` endpoint that lists all available tasks for the plugin. The `order` parameter in the `add_ml_service` function determines the order in which the tasks are listed.

### 2.11. Expose the `typer` App

At the end of your `main.py` file, expose the `typer` app from the `ml_service` instance:

```python
app = ml_service.app
```

## 3. Plugin Registration

To make your plugin visible to the RescueBox application, you need to register it in `rescuebox/plugins/__init__.py`. Import your plugin's `typer` app and add it to the `plugins` list.

```python
# rescuebox/plugins/__init__.py

from my_new_plugin.main import app as my_new_plugin_app, APP_NAME as MY_PLUGIN_APP_NAME

# ... other plugin imports

plugins: list[RescueBoxPlugin] = [
    # ... other plugins
    RescueBoxPlugin(my_new_plugin_app, MY_PLUGIN_APP_NAME, "My New Plugin"),
]
```

## 4. Testing Your Plugin

Testing is a crucial part of the plugin development process. The `rb.lib.common_tests.RBAppTest` class provides a convenient way to test your plugin's CLI commands and API endpoints.

### 4.1. Test Class Setup

In your `tests/test_main.py` file, create a test class that inherits from `RBAppTest`:

```python
from rb.lib.common_tests import RBAppTest
from my_new_plugin.main import app as cli_app, APP_NAME, create_task_schema
from rb.api.models import AppMetadata

class TestMyNewPlugin(RBAppTest):
    def setup_method(self):
        self.set_app(cli_app, APP_NAME)

    def get_metadata(self):
        return AppMetadata(
            plugin_name=APP_NAME,
            name="My New Plugin",
            author="Your Name",
            version="0.1.0",
            info="A short description of what this plugin does.",
        )

    def get_all_ml_services(self):
        return [
            (0, "my-task", "My Plugin Task", create_task_schema()),
        ]
```

### 4.2. Writing Tests

You can now write tests for your plugin's CLI commands and API endpoints. The `RBAppTest` class provides a `runner` for testing CLI commands and a `client` for testing API endpoints.

Here are some examples from the `audio-transcription` plugin's tests:

**CLI Command Test:**

```python
def test_cli_command(self, caplog):
    with caplog.at_level("INFO"):
        api_path = f"/{APP_NAME}/my-task"
        full_path = ... # Path to your test data
        result = self.runner.invoke(cli_app, [api_path, str(full_path)])
        assert result.exit_code == 0
        # Add assertions to check the output
```

**API Endpoint Test:**

```python
def test_api_command(self):
    api_path = f"/{APP_NAME}/my-task"
    full_path = ... # Path to your test data
    input_json = {
        "inputs": {
            "input_dir": {
                "path": str(full_path),
            }
        }
    }
    response = self.client.post(api_path, json=input_json)
    assert response.status_code == 200
    # Add assertions to check the response body
```

**Negative Testing:**

It is also important to test for negative cases, such as when the input is invalid. Here is an example of a negative test from the `audio-transcription` plugin:

```python
def test_negative_api_transcribe_command(self):
    """pass in valid directory but no audio files , expect 422 validation error"""
    transcribe_api = f"/{APP_NAME}/transcribe"
    full_path = Path.cwd() / "src" / "audio-transcription" / "tests" / "negative"
    input_json = {
        "inputs": {
            "input_dir": {
                "path": str(full_path),
            }
        }
    }
    response = self.client.post(transcribe_api, json=input_json)
    assert response.status_code == 422
    resp = json.loads(json.dumps(response.json()))
    assert resp and "No file extensions matching" in resp["detail"]["error"]
```

By writing comprehensive tests, you can ensure that your plugin is working correctly and is well-integrated into the RescueBox ecosystem.

## 5. Advanced Plugin Development

For more complex plugins, you may need to consider the following topics.

### 5.1. Resource Management

If your plugin requires additional resources, such as pre-trained models or templates, you should package them within the `resources` directory. You can then access these resources from your plugin's code using the `pathlib` module.

```python
from pathlib import Path

model_path = Path(__file__).resolve().parent / "resources" / "my_model.onnx"
```

### 5.2. Performance and Benchmarking

For computationally intensive plugins, it is important to benchmark their performance and document the results. The `face-detection-recognition` plugin, for example, includes a `benchmark_testing_CPU_RAM.md` file that documents the plugin's performance on different hardware configurations. This information is valuable for users who need to understand the resource requirements of the plugin.

### 5.3. Plugin-Specific Documentation

For plugins with complex logic, it is a good practice to include additional documentation within the plugin's directory. This can include markdown files that explain the plugin's architecture, algorithms, or any other relevant details. The `face-detection-recognition` plugin, for example, includes a `faster_finding.md` file that explains the logic behind the face detection algorithm.

### 5.4. Using ONNX Models

Many of the plugins in RescueBox use ONNX models for machine learning tasks. ONNX is an open format for representing machine learning models, and it allows you to use models from different frameworks in your plugin.

#### Creating an ONNX Model

If you have a model in a different format, such as PyTorch or TensorFlow, you will need to convert it to ONNX. The process for doing this will vary depending on the original framework, but there are many resources available online to guide you. The `deepfake-detection` plugin, for example, provides a detailed guide on how to convert a PyTorch model to ONNX in its documentation.

#### Using an ONNX Model in Your Plugin

Once you have an ONNX model, you can use it in your plugin with the `onnxruntime` library. Here is an example from the `deepfake-detection` plugin of how to load and use an ONNX model:

```python
import onnxruntime as ort
from pathlib import Path

model_dir = Path(__file__).resolve().parent / "resources" / "onnx_models"
facecropper = ort.InferenceSession(
    str(model_dir / "face_detector.onnx"),
    providers=["CUDAExecutionProvider", "CPUExecutionProvider"],
)

# ...

preprocessed_image = model.preprocess(image, facecrop=facecropper)
prediction = model.predict(preprocessed_image)
processed_prediction = model.postprocess(prediction)
```

# RescueBox Plugin Development FAQ

This document answers frequently asked questions about creating plugins for RescueBox.

---

### Q: What is the basic structure of a RescueBox plugin?

**A:** A plugin is a self-contained Python project within the `src/` directory. For complex plugins, the recommended structure is:

```
my-new-plugin/
├── pyproject.toml
├── my_new_plugin/
│   ├── main.py
│   ├── app-info.md
│   ├── models.py
│   └── resources/
└── tests/
    └── test_main.py
```

---

### Q: How do I define my plugin's dependencies?

**A:** Dependencies are defined in the `pyproject.toml` file under the `[tool.poetry.dependencies]` section. For example:

```toml
[tool.poetry.dependencies]
python = "^3.11"
onnxruntime = "^1.15.1"
```

---

### Q: What is the purpose of the `MLService` class?

**A:** The `MLService` class is a helper provided by the RescueBox library (`rb.lib.ml_service`). It simplifies the process of creating `typer` CLI commands and their corresponding FastAPI API endpoints, handling much of the boilerplate code for you.

---

### Q: How do I provide a description for my plugin in the UI?

**A:** It is best practice to create an `app-info.md` file in your plugin's main directory. You can then read this file and pass its content to the `info` parameter of the `ml_service.add_app_metadata()` function.

---

### Q: How are inputs and outputs for a plugin defined and validated?

**A:** Inputs and outputs are defined as Pydantic models in a `models.py` file within your plugin. These models, which inherit from base classes in `rb.api.models`, are used for data validation. You can add custom validation logic using Pydantic's `@field_validator` and `@model_validator` decorators.

---

### Q: What is a `TaskSchema` and why is it needed?

**A:** A `TaskSchema` defines the expected inputs and parameters for a plugin's task. This schema is crucial because the RescueBox Desktop UI uses it to dynamically generate user interface elements (like file pickers, text boxes, and dropdowns) for your plugin's tasks.

---

### Q: How can my plugin accept parameters from the user?

**A:** You can define parameters by adding a `ParameterSchema` to the `parameters` list within your `TaskSchema`. The `rb.api.models` module provides various parameter types, such as `EnumParameterDescriptor` for dropdowns and `RangedFloatParameterDescriptor` for sliders.

---

### Q: How do I register my new plugin so the application can find it?

**A:** You must import your plugin's `typer` app into `rescuebox/plugins/__init__.py` and add it to the `plugins` list. This makes the plugin discoverable by the main application and its API.

---

### Q: How should I test my plugin?

**A:** The `rb.lib.common_tests.RBAppTest` class provides a testing framework. You should create a test class that inherits from it. This framework provides a `runner` to test CLI commands and a `client` to test API endpoints. It is important to write tests for both successful execution and negative cases (e.g., invalid input).

---

### Q: My plugin uses a large model file. How should I include it?

**A:** Large files like machine learning models should be placed in the `resources/` directory within your plugin. You can then access them from your code using Python's `pathlib`.

---

### Q: How can I use a pre-trained ML model (like from PyTorch or TensorFlow) in my plugin?

**A:** The recommended approach is to convert your model to the ONNX (Open Neural Network Exchange) format. You can then bundle the `.onnx` file in your plugin's `resources/` directory and use the `onnxruntime` library to load and run the model.

### Not currently implemented: <br />
If the plugin is experimental, add it to the `experimental_plugins` list in `rescuebox/plugins.py`.



