# Onboarding

Python 3.11+ is required. Poetry and Invoke are used to manage dependencies and tasks.

```bash
pip install poetry invoke
```

Ollama is required to run AI tools. See [Ollama installation guide](https://ollama.com/).


## Setup

Clone the repo:

```bash
git clone https://github.com/UMass-Rescue/RescueBox.git
```

Install setup dependencies:
```bash
# RescueBox/
poetry install
```

Run rescuebox:

```bash
rescuebox --help
```

Run RescueBox API:

```bash
./run_server
```

Run rescuebox-autoui:

```bash
cd web/rescuebox-autoui
npm install
npm build:watch
```
