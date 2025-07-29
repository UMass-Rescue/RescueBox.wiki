# In Progress

#### RescueBox is a set of tools for law enforcement to assist with investigations.  
#### RescueBox tools are a set of plugins that implement a cli and a rest api to interface.

#### Build steps

See the RescueBox [README_EXE](https://github.com/UMass-Rescue/RescueBox/blob/main/README_EXE.txt) for instructions on how to build the backend fastapi server. 


```
# /
./run_server
```

Then visit `http://localhost:8000/` to interact with the Rest-Interface.

### Building the static assets

AutoUI uses [Vite](https://vitejs.dev/) to build the static assets. To build the assets, run:

```
# /web/rescuebox-autoui
npm run build
```

or

```
# /web/rescuebox-autoui
npm run build:watch
```

The built assets will be in `src/rb-api/rb/api/static/index`. They are then served by the API static file server.

