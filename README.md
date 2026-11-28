# FastAPI configuration example

A small exercise from a TestDriven course on FastAPI and Docker. The application has one endpoint, `GET /ping`, which returns a greeting and two settings. It runs directly with Uvicorn. This checkout contains the Python service and pinned dependencies. Docker files and a test suite are absent.

## Run the service

Use Python 3.12. From the repository root, create a virtual environment and activate it.

```sh
python -m venv .venv
```

On macOS or Linux, run `source .venv/bin/activate`. In Windows PowerShell, run `.\.venv\Scripts\Activate.ps1`. Then start the server from `project`, where Python can import the `app` package.

```sh
cd project
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

Open [the ping endpoint](http://127.0.0.1:8000/ping) or send a request from another terminal.

```sh
curl http://127.0.0.1:8000/ping
```

```json
{"ping":"pong!","environment":"dev","testing":false}
```

![Swagger UI showing HTTP 200 and a JSON response with environment dev and testing false.](docs/screenshots/ping.png)

*Swagger UI after executing `GET /ping`. The example server used port 18752. Uvicorn uses port 8000 by default.*

## Try a different environment

Stop Uvicorn with Ctrl+C. Set the environment variables `ENVIRONMENT` to `staging` and `TESTING` to `true` in the terminal where you start the server. Restart it and request `/ping` again. The JSON should now contain `"environment":"staging"` and `"testing":true`.

[The route](project/app/main.py) gets its settings through a FastAPI dependency. [The settings class](project/app/config.py) reads the environment and caches the result for the process. To try the same request interactively, open [Swagger UI](http://127.0.0.1:8000/docs).
