Python 3.11+ is required. Poetry is used to manage dependencies and tasks.

```bash
install pre-reqs
pip install poetry
```

Ollama is required to run AI tools. See [Ollama installation guide](https://ollama.com/).
Some of the plugns have pre-reqs like UFDR-Mounter needs Winfsp installed.

## Setup

Clone the repo:

```bash
git clone https://github.com/UMass-Rescue/RescueBox.git
```

Install setup dependencies:
```bash
# cd RescueBox/
poetry install
```
this src is tested on windows. pyproject.toml may need updates on mac/linux


Run RescueBox API for use with Desktop UI:

```bash
# cd RescueBox/
./run_server
```
Run rescuebox-Autoui: by browing http://localhost:8000/ , this UI is useful in dev mode only.

Run rescuebox-UI for customer experience : 

Install RescueBox Desktop [desktop](https://github.com/UMass-Rescue/RescueBox/tree/main/RescueBox-Desktop)
 and  follow the readme to start the Desktop. refer  these [docs/screenshots](https://umass-my.sharepoint.com/:u:/r/personal/jaikumar_umass_edu/Documents/RescueBox-Desktop%20Setup%202.1.0.zip?csf=1&web=1&e=D3zwED)


