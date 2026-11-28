# Testing

## Setup

- Python 3 environment with the packages of `ha_entity_explorer/requirements.txt` (it includes `pytest`, Flask, PyYAML, requests, python-dateutil). Use a virtualenv on a local filesystem if the checkout is on a slow mount.
- No pytest configuration file exists (no `pytest.ini`, `pyproject.toml`, `setup.cfg`, `conftest.py`): defaults apply, tests are `tests/test_*.py`, async plugins are not needed (no async code).
- Importing `ha_entity_explorer.server` has side effects at import time (`load_config()` in `ha_entity_explorer/server.py`):
  - it needs ha_entity_explorer/app_config.yaml (gitignored; a plain copy of `ha_entity_explorer/app_config.yaml.example` works, all its placeholders are non-empty) and `config.py::load_config` calls `sys.exit(1)` when the file is missing or `home_assistant.url` / `api_token` is empty; no network call happens at import;
  - it raises `ValueError` when `app.secret_key` is empty, unless `FLASK_DEBUG=true` is set;
  - `server.py` imports `config` and `ha_api` as top-level modules while the tests import `ha_entity_explorer.server`: both the repository root and `ha_entity_explorer/` must be importable (for example `PYTHONPATH=.:ha_entity_explorer`). Unverified by a run in this session; if collection fails with `ModuleNotFoundError: config`, this is the cause.
- There is no CI job running the tests (`.github/workflows/addon-builder.yaml` only builds images on tags): tests are run by the developer or agent.

## Running

Run from the repository root.

| Goal | Command |
| --- | --- |
| One file | `PYTHONPATH=.:ha_entity_explorer python -m pytest -q tests/test_history_export.py` |
| One test | `PYTHONPATH=.:ha_entity_explorer python -m pytest -q tests/test_history_import.py::<test_name>` |
| Whole suite | `PYTHONPATH=.:ha_entity_explorer python -m pytest -q tests` (three small files, a few seconds; still run it as a background task if the environment is slow) |

Never poll a running job: start it in the background and wait for the completion notification.

## Layout

| File | Covers |
| --- | --- |
| `tests/test_history_export.py` | `HomeAssistantAPI.get_history` query options (`minimal_response`, `no_attributes` omitted when off, `significant_changes_only` always sent), export routes with `significant_changes_only`, and text checks on the export checkbox in `templates/index.html` and `static/js/main.js` |
| `tests/test_history_import.py` | `process_imported_json_data` with the `ha-better-history-series-v1` format (invalid points dropped, sorting, ranges, errors) and entity/attribute exports; cleans `imported_data_cache` afterwards |
| `tests/test_invariant_server.py` | security invariant: the login `next` parameter never redirects to an external host |

- Flat files, no sub-folders, no `__init__.py`, no shared fixtures: each test builds its own data. Reuse the patterns of the existing files rather than adding a conftest for one test.

## Patterns

- Routes: `app.test_client()` from `ha_entity_explorer.server`.
- Disable authentication in a test with `patch("ha_entity_explorer.server.load_users", return_value={})`.
- Never call a real Home Assistant: patch `ha_entity_explorer.server.ha_api.get_history` (or `HomeAssistantAPI._request` for client-level tests) with canned history lists.
- Processing helpers (`process_imported_json_data`, `process_climate_history`, `process_generic_history`) are plain functions: call them directly with literal data; they return `(dict, status)` for imports.
- Entity ids in tests are placeholders (`sensor.test`, `climate.living_room`).
- State shared across tests: `imported_data_cache` (pop what you add) and `login_attempts` (a failed login in one test counts for the next; tests use the safe localhost client so no ban file is written).
- `server.py` imports the top-level `ha_api` module, a different module object from `ha_entity_explorer.ha_api`: for route tests patch the instance `ha_entity_explorer.server.ha_api`, never the class imported from `ha_entity_explorer.ha_api`.
- `tests/test_invariant_server.py` does not patch `load_users`: it reads users.yaml from the working directory. Without a matching file there the login fails, the redirect assertions never run and the test passes without checking anything; the fifth case also hits the shared `login_attempts` limit (403).

## What to test

- A new route: authenticated and unauthenticated behaviour, the whitelist/blacklist 403, missing and invalid parameters, the Home Assistant error path (`HomeAssistantAPIError` to JSON error).
- Import or export changes: round trip (what the export writes the importer accepts), malformed input (wrong types, empty lists, non-finite numbers, bad ZIP, several JSON files in one ZIP).
- A bug fix: a failing test first.
- Do not write tests that need network access, a real Home Assistant, or a browser.
