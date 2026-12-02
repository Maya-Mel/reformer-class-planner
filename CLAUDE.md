# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

An AI agent (Google Gemini with function calling) that plans safe Pilates reformer classes from a plain-language request. The safety logic lives in plain Python code and in data written by an instructor. The model only chooses which tools to call and writes the final class.

## Commands

Setup (Windows, PowerShell):

```
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

You need a `.env` file in the repo root that contains `GEMINI_API_KEY=...`. It is loaded by `ai_client.py` through python-dotenv.

- `python agent.py`: runs the agent on the sample request in its `__main__` block.
- `uvicorn api:app --reload`: starts the web server. The page is at `http://127.0.0.1:8000`, and `--reload` restarts the server when a file changes.
- `python mcp_server.py`: starts the MCP server over stdio. You don't normally run it by hand, because Claude Code starts it through `.mcp.json`.
- `docker build -t reformer-class-planner .` and then `docker run --rm -p 8000:8000 --env-file .env reformer-class-planner`: build and run the web app in a container. Rebuild after every code change, because the code is copied into the image at build time.
- `python ai_client.py`: a smoke test of the Gemini client.
- `python check_models.py`: shows which Gemini models currently respond. It sends real requests to Gemini. It is a manual check, and its name doesn't start with `test_` so that pytest doesn't collect it.
- `python planner.py`: runs the older pipeline version. Its AI call is commented out.

Tests use pytest and live in `tests/`. Run them from the repo root with the venv active:

- `python -m pytest`: runs all the tests.
- `python -m pytest tests/test_tools.py::test_exercise_ids_are_unique`: runs a single test.

The tests don't call Gemini. `tests/test_tools.py` tests the tools and also checks `data/exercises.json`. `tests/test_api.py` tests the routes and replaces `run_agent` with a fake function through `monkeypatch`. `tests/test_ai_client.py` tests the fallback in `generate_with_fallback` and replaces `client.models.generate_content` with a fake function through `monkeypatch`. `tests/test_mcp_server.py` checks that the MCP server exposes exactly the three tools, and calls `check_class_safety` through the server. It doesn't need `GEMINI_API_KEY`, because `mcp_server.py` imports only `tools.py`. Run it alone with `python -m pytest tests/test_mcp_server.py`. Importing `api` or `ai_client` still creates the Gemini client in `ai_client.py`, so `GEMINI_API_KEY` must be set (any value works) even though no request is sent. The approved contraindication vocabulary is `KNOWN_CONDITIONS`, and it now appears in two places: in `tools.py`, where the tools use it to reject unknown conditions, and as a separate copy in `tests/test_tools.py`, where it checks the data. The two copies are kept on purpose, and a test checks that they are identical. When a new condition is added to the data, add it to both lists, or the tests fail or the tools reject the condition.

There is no linter or build step. `tools.py` and `api.py` build their file paths from their own location (`DATA_FILE` for `data/exercises.json`, `PAGE_FILE` for `static/index.html`), so they work from any folder. Keep using this pattern for new file paths. Still run the tests from the repo root: `python -m pytest` adds the current folder to the import path, which is how `tests/` can import `tools` and `api` (plain `pytest` fails with `ModuleNotFoundError`). Run `uvicorn api:app` from the repo root too, because uvicorn looks for `api.py` in the current folder.

## Architecture

**Data (`data/exercises.json`).** Each exercise has `id`, `name`, `series`, `springs`, `position`, `level`, `body_focus` (list) and `contraindications` (list) fields, plus a `description`. The values in `contraindications` are a fixed snake_case vocabulary, such as `pregnancy`, `knee_injury` and `lower_back_pain`. The `conditions` arguments of the tools must use exactly these strings, and the tools raise `ValueError` on any other string (see below). The instructor wrote this data, so don't generate or "improve" exercise content.

**Tools (`tools.py`).** These are plain functions that work on the exercise list, which is loaded once when the module is imported. `tools.py` defines `KNOWN_CONDITIONS` and `KNOWN_LEVELS`. `find_exercises` raises `ValueError` on an unknown level, and both `find_exercises` and `check_class_safety` raise `ValueError` on an unknown condition (through `validate_conditions`). This closes the old gap where a string like `"knee injury"` silently filtered out nothing. `get_exercise_details` doesn't validate, and returns `None` for an unknown ID. `find_exercises` matches the level exactly (asking for `beginner` returns only beginner exercises) and excludes any exercise that is contraindicated for any condition. `check_class_safety` returns a list of problem strings, and an empty list means the class is safe. Gemini builds each tool's schema from the function's **type hints and docstring**. Editing a signature or a docstring therefore changes what the model sees and how it calls the tool.

**Agent loop (`agent.py`).** Automatic function calling is turned off on purpose. Instead, `run_agent` runs the loop by hand:
1. It sends the whole `contents` history to the model.
2. It appends the model's reply to the history.
3. If the reply has function calls, it runs each one through the `TOOLS` name-to-function map, appends the results as one user turn, and repeats.

If a tool raises `ValueError`, the loop doesn't crash. It prints the error and sends `{"error": "<message>"}` back to the model as the tool result, so the model can fix its arguments and try again. The error messages list the valid values for this reason. Only `ValueError` is caught. Any other exception, such as a wrong argument name, still stops the agent.

The loop stops when the reply has no function calls, or after `MAX_STEPS` (10) steps. A new tool must be added in three places in `agent.py` (the import, `config.tools` and the `TOOLS` dict), and also registered in `mcp_server.py`. `SYSTEM_INSTRUCTION` holds the class rules and the safety rules. These include a mandatory `check_class_safety` call before the final answer, a minimum number of exercises per muscle group (checked against `body_focus`), exercise names in English, and cues in natural Hebrew.

**AI client (`ai_client.py`).** It holds one shared `genai.Client` with a 120-second timeout and SDK retries turned off. `generate_with_fallback` tries each model in `MODELS` in order. It moves to the next model in two cases: on `errors.ServerError` (503/504, the model is busy) and on `errors.ClientError` with code 429 (the free-tier quota for that model is used up). Any other `ClientError`, such as an invalid API key or a bad request (400), is raised right away on purpose, because trying another model wouldn't fix it. If every model fails, it raises `RuntimeError`. Every model call should go through this function.

**Web API (`api.py`) and page (`static/index.html`).** A FastAPI app with two routes. `GET /` returns the page. `POST /class` takes `level`, `conditions` and `focus_areas`. It rejects an unknown level or condition with 400 before any model call, builds a plain-English request sentence, and passes it to `run_agent`. If the agent raises any exception, it returns 503 with a Hebrew message. `focus_areas` is not validated and the tools don't use it; it only goes into the sentence for the model.

**MCP server (`mcp_server.py`, `.mcp.json`).** It wraps the three functions from `tools.py` with `MCPServer` and `add_tool`, so MCP clients such as Claude Code can call them directly, without Gemini. Like Gemini, the MCP server builds each tool's schema from the type hints and docstring. `.mcp.json` in the repo root registers the server for Claude Code: it runs `.venv/Scripts/python.exe mcp_server.py` from the repo root, so the venv must exist and have the `mcp` package installed. The path is Windows-only. A new tool must also be registered here with `mcp.add_tool`, so a new tool now goes in four places: the import, `config.tools` and the `TOOLS` dict in `agent.py`, and `mcp_server.py`.

**Docker (`Dockerfile`, `.dockerignore`).** The image is based on `python:3.13-slim`. It installs `requirements.txt` first, so the dependencies layer is cached while only code changes, then copies the repo and runs `uvicorn api:app --host 0.0.0.0 --port 8000`. `--host 0.0.0.0` is needed so the port can be reached from outside the container. The image runs only the web app, not the agent's `__main__` or the MCP server. `.dockerignore` excludes `.env`, `.venv`, `.git`, `__pycache__` and `.pytest_cache`. The API key must never be in the image: it is passed only at run time with `--env-file .env`. Inside the container there is no `.env` file, so `load_dotenv` in `ai_client.py` finds nothing and the key comes from the environment variable. `--env-file` doesn't strip quotes, so `.env` must hold the key without quotes. Never add `.env` to the image or put the key in an `ENV` line in the Dockerfile.

The page is a single HTML file with inline CSS and JavaScript and no libraries. It loads only the Rubik font from Google Fonts. The colors are dusty pink CSS variables on `:root`, with a dark version under `prefers-color-scheme: dark`. Only the visible label text of an option may change; its `value` must stay as it is. Its radio and checkbox values are a third copy of `KNOWN_LEVELS` and `KNOWN_CONDITIONS`, and no test checks that they match. The body-area checkboxes are 8 Hebrew groups instead of the raw `body_focus` values. Each checkbox's `value` holds one or more `body_focus` values separated by commas (for example `core,obliques`), and `focusValues` splits them before sending. Some `body_focus` values have no checkbox (for example `balance` and `spine_mobility`). `showLesson` builds the lesson from the model's Markdown with `textContent`, never `innerHTML`. It keeps the exercise numbers counting across blank lines, puts indented `*` lines inside the exercise above them, and removes the number from the start of headings.

**`planner.py`** is the older pipeline. Code filters the exercises and passes them to a single prompt, with no tools involved. It is kept so the two approaches can be compared, and it is not used by the agent.

## Rules
- I'm learning. Explain every change in simple terms before making it, and ask before editing files.
- Never change contraindications in data/exercises.json without asking me. I'm the Pilates instructor, and safety data is my decision.
- Every tool in tools.py must keep its type hints and docstring, because the agent reads them.
- Never commit the .env file or any API key, and never put the key in the Docker image.