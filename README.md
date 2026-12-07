# QA Command Center

A Python test automation framework that tests a small real-time chat application at four levels: browser UI, REST API, WebSocket, and load. Tests run with Pytest, and a Jenkins pipeline runs them on every build.

The chat application (a REST API and a WebSocket server) is part of this repo, so every test target can be started locally with one command.

## What is tested

| Area | Tool | Target | Tests |
|---|---|---|---|
| UI | Selenium, Page Object Model | Login flow on saucedemo.com, a public practice site | 4 |
| REST API | Pytest, requests, jsonschema | JSONPlaceholder (public practice API) and the chat REST API in this repo | 16 |
| WebSocket | Pytest, websockets | Chat server in this repo | 11 |
| Load | JMeter | Chat REST API in this repo | 4 runs |

Total: 31 automated tests, all passing.

```
pytest -v
31 passed
```

![All 31 tests passing](docs/pytest-31-passed.png)

## How it fits together

```mermaid
flowchart LR
  P["Pytest framework"] -->|Selenium| UI["saucedemo.com practice site"]
  P -->|requests| API["Chat REST API (FastAPI)"]
  P -->|websockets| WS["Chat WebSocket server"]
  J["JMeter"] -->|load| API
  CI["Jenkins pipeline"] --> P
```

## What the tests cover

**UI (Selenium).** Page Object Model with a `LoginPage` class, a driver fixture, and parametrized tests for a successful login and three failure cases (locked-out user, wrong password, empty fields). A failed UI test saves a screenshot to `reports/screenshots`.

**REST API.** Status codes (200, 201, 404, 422), JSON schema validation, input validation (empty text, text over 500 characters, missing fields), and a response-time check. The chat API ships with Swagger docs.

![Swagger docs for the chat API](docs/swagger-docs.png)

**WebSocket.** Connect and ping, message delivery to every connected client, invalid JSON and unknown message types, bad chat text (empty, wrong type, over 500 characters), round-trip latency over 20 pings, 100 messages on one connection, and reconnect after disconnect.

**Reports and markers.** Tests carry `smoke`, `regression`, `ui`, `api` and `websocket` markers. Each run writes an HTML report to `reports/report.html`.

![HTML test report](docs/html-report.png)

## Load test results

JMeter, 3 requests per user loop (GET health, POST message, GET messages), 10 second ramp-up, 100 loops per user except the first row.

| Virtual users | Requests | Errors | Throughput | Average | 95th percentile |
|---|---|---|---|---|---|
| 20 (50 loops) | 3,000 | 0% | 312 req/s | 1.9 ms | 3 ms |
| 100 | 30,000 | 0% | 1,115 req/s | 58 ms | 91 ms |
| 300 | 90,000 | 0% | 936 req/s | 285 ms | 482 ms |
| 600 | 180,000 | 0% | 998 req/s | 568 ms | 565 ms |

What the numbers show: throughput stops growing at about 1,000 requests per second, so extra users wait in line and response times rise, but no request failed.

How to read them honestly: each run was done once, on one laptop that ran both JMeter and the API, with a single API process. The cause of the plateau has not been tested. Those two facts are the likely suspects.

![JMeter statistics at 300 users](docs/jmeter-300-users.png)

## CI pipeline

The `Jenkinsfile` defines three stages: set up a virtual environment and install dependencies, run the smoke tests, then run the full regression and publish the JUnit results and HTML report. Chrome runs headless in CI (`HEADLESS=1`).

![Jenkins pipeline run](docs/jenkins-pipeline.png)

## Run it yourself

Requirements: Python 3.11, Google Chrome, and Java 21 or 25 (for JMeter).

```bash
git clone https://github.com/adarshpj09/QA-Command-Center.git
cd QA-Command-Center
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Run everything, or only part of it:

```bash
pytest -v
pytest -m smoke -v
pytest api_tests -v
pytest ws_tests -v
```

Run the UI tests without opening a browser window (Windows):

```bash
set HEADLESS=1
pytest tests -v
```

Start the chat REST API and open the Swagger docs at `http://127.0.0.1:8000/docs`:

```bash
uvicorn app_under_test.chat_api:app --port 8000
```

Run a load test against the running API (set your own JMeter path and user count):

```bash
jmeter -n -t performance/chat_api_load.jmx -Jthreads=100 -Jrampup=10 -Jloops=100 -l performance/results-100.jtl -e -o performance/html-report-100
```

## Project structure

```
app_under_test/
  chat_api.py          REST API (FastAPI)
  chat_server.py       WebSocket chat server
api_tests/             REST API tests
pages/                 Page Object Model classes
tests/                 Selenium UI tests
ws_tests/              WebSocket tests
performance/           JMeter test plan
conftest.py            Fixtures: browser driver, WebSocket server
pytest.ini             Markers and report settings
Jenkinsfile            CI pipeline
```

## Limitations

- The UI tests target a public practice site, not the chat application, because the chat application has no web frontend yet.
- Each API worker keeps messages in memory, so running more than one worker gives each its own message list.
- Load numbers come from a single local machine and a single run per load level.

## Not done yet

SQL checks against a database, a Postman collection, and an AI-assisted test generation module.
