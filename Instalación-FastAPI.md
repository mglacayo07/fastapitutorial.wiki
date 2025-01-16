1. Crea tu ambiente
```terminal
python3 --version
python3 -m venv apienv
source apienv/bin/activate
pip install "fastapi[standard]"
```

2. Crea tu primer archivo `main.py`
```python
from typing import Union

from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"Hello": "World"}


@app.get("/items/{item_id}")
def read_item(item_id: int, q: Union[str, None] = None):
    return {"item_id": item_id, "q": q}
```

3. Correlo
```
fastapi dev main.py
```
```
   FastAPI   Starting development server 🚀
 
             Searching for package file structure from directories with __init__.py files
             Importing from /Users/marialacayo/Developer/EGO/api_ego
 
    module   🐍 main.py
 
      code   Importing the FastAPI app object from the module with the following code:
 
             from main import app
 
       app   Using import string: main:app
 
    server   Server started at http://127.0.0.1:8000
    server   Documentation at http://127.0.0.1:8000/docs
 
       tip   Running in development mode, for production use: fastapi run
 
             Logs:
 
      INFO   Will watch for changes in these directories: ['/Users/marialacayo/Developer/EGO/api_ego']
      INFO   Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
      INFO   Started reloader process [2843] using WatchFiles
      INFO   Started server process [2845]
      INFO   Waiting for application startup.
      INFO   Application startup complete.```

4. Prueba las ligas interactivas

[http://127.0.0.1:8000/items/5?q=somequery](http://127.0.0.1:8000/items/5?q=somequery)
Documentación interactiva de la API[http://127.0.0.1:8000/docs.](http://127.0.0.1:8000/docs.) [http://127.0.0.1:8000/docs.]
Documentación de API Alternativa[http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

