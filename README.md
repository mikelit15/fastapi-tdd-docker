# FastAPI configuration example

This TestDriven course exercise shows Python developers how a FastAPI endpoint gets configuration from the environment. It has one application endpoint, `GET /ping`. The response combines a fixed greeting with the settings the server is actually using, so you can compare two runs without changing the handler.

![Swagger UI shows HTTP 200 with the ping response, dev environment and false testing flag.](docs/screenshots/ping.png)

## Read the settings through the API

Open `/docs` and execute **GET /ping** in Swagger UI, or request `/ping` directly. With the default settings the server returns HTTP 200 and this JSON body.

```json
{"ping":"pong!","environment":"dev","testing":false}
```

Set `ENVIRONMENT=staging` and `TESTING=true` in the server's environment and restart it. The same request now returns `"environment":"staging"` and `"testing":true`. Pydantic Settings reads the variables and converts the testing flag to a Boolean. FastAPI supplies the cached settings object to the route through `Depends`. Uvicorn serves the application. The exercise runs directly in Python. The repository contains the service and its pinned dependencies. [Settings class](project/app/config.py) · [Route](project/app/main.py)

## What the client can change

The endpoint takes no request body or query parameters. An API client chooses when to ask for the current settings. The person starting the service chooses their values. Sending `/ping?testing=true` to a default instance still reports `false` because the route never reads a query parameter. The `ping` field stays `"pong!"` in either environment.

The first call to the settings dependency constructs a Pydantic settings object. Python's `lru_cache` then returns that object on later requests in the same process. Restarting Uvicorn after an environment change makes the comparison repeatable. Swagger UI's **Try it out** and **Execute** buttons show the request URL, status and response together, so the exercise can be completed from the browser.

## Inspect the contract from a client

A staging process started with `TESTING=true` returned the following body for `GET /ping?testing=false`.

```json
{"ping":"pong!","environment":"staging","testing":true}
```

To see why the URL cannot override that flag, open `/openapi.json` and find `paths → /ping → get`. The operation has no declared query parameters. In Swagger UI, **Try it out** therefore shows an **Execute** button without an input for `testing`. A client looking for a Boolean should read the JSON field directly. The string `"true"` and the JSON value `true` have different types. Requesting `POST /ping` returns 405 because the route accepts GET.

## Run locally

In an activated Python 3.12 environment, run the following from the repository root, then open [Swagger UI](http://127.0.0.1:8000/docs).

```sh
cd project
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```
