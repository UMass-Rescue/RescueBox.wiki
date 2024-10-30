# rb-api

RescueBox API. This is a FastAPI application that provides a set of endpoints for the RescueBox project by converting the existing CLI commands into REST API endpoints. It is intended to be run in a container.

## Running the API

With docker

```bash
# src/rb-api
docker compose up
```

Without docker

```bash
# src/rb-api
poetry install
python -m rb.api.main

# or

# /
./run_server
```

In both cases, the API will be available at http://localhost:8000.

To run tests from the root directory, be sure to run `poetry install --with api` to install the dependencies for the API. Then run `pytest` from the root directory.