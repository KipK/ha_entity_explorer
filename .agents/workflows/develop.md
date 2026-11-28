# Develop

Rules for working on this Python (Flask) and plain JavaScript code base. Binding rules are in `context/principles.md`; traps are in `context/pitfalls.md`.

## Where code goes

- Server logic: `ha_entity_explorer/server.py` (routes and history/import processing), `ha_entity_explorer/ha_api.py` (anything that calls Home Assistant), `ha_entity_explorer/config.py` (settings and entity filtering). Do not put Home Assistant HTTP calls in `server.py`: add a method to `HomeAssistantAPI`.
- Front end: `ha_entity_explorer/static/js/main.js`, strings in `ha_entity_explorer/static/js/i18n.js`, markup in `ha_entity_explorer/templates/index.html`. No build step: edit the files that are served.
- Settings: follow the checklist in `context/architecture.md` ("Where do I change X"), add-on options need `config.yaml` and `run.sh` as well.
- Python modules are imported as top-level names (`from config import ...`, `from ha_api import ...`); keep that style.

## How code is written

- Python: type hints on new functions, docstrings that explain intent, early returns, named constants (see `MAX_LOGIN_ATTEMPTS`, `BETTER_HISTORY_FORMAT`). Use the helpers that exist (`validate_entity_access`, `process_*_history`, `_parse_import_timestamp`) instead of a parallel path.
- Errors: Home Assistant failures surface as `HomeAssistantAPIError` and become JSON `{"error": ...}` answers with a status code; do not swallow exceptions or return a 200 with an empty body to hide a failure.
- Every new route is decorated with `@login_required`, calls `validate_entity_access` when it handles an entity id, and validates and bounds its inputs (dates parsed with `dateutil`, keys, uploaded content) before use.
- Logging: never print the token, the session key, passwords or full app_config.yaml content. Messages are English.
- JavaScript: keep the existing global-function style; functions called from inline `onclick` are exported on `window`. Use relative `api/...` URLs through axios (Ingress), or `window.APP_ROOT` for non-axios requests. Escape user or entity text inserted into HTML with `escapeHtml`.
- UI text: add the key in both `fr` and `en` of `i18n.js`; the login page is not translated.
- Styles go in `ha_entity_explorer/static/css/style.css`; the login page has its own inline CSS.
- Comments and docstrings are English and explain why.

## Performance

- History requests can return many thousands of entries: process in one pass, return parallel arrays (as `process_generic_history` does), no per-entry Home Assistant calls, no quadratic loops. `get_entity_details` and `get_imported_details` scan entries linearly; keep any new lookup bounded.
- Exports and imports hold the whole payload in memory (JSON text, parsed data, ZIP buffer): do not add further copies of large lists, and free import data explicitly (`imported_data_cache`).
- The Flask server is shared by all users: no `sleep`, no unbounded loops or long-held locks in request handlers; Home Assistant calls use the 30 s timeout of `HomeAssistantAPI._request`.

## Documentation

- After a user-visible change update `ha_entity_explorer/README.md`, `ha_entity_explorer/DOCS.md` (options table, security section) and the root `README.md` feature list when relevant. Docs describe the current state. The changelog is the only place that lists changes (see `workflows/release.md`).
- Configuration examples (`ha_entity_explorer/app_config.yaml.example`, `ha_entity_explorer/users.yaml.example`) carry placeholders only.

## Before handing over

1. Targeted tests, then the related files (`workflows/testing.md`); new behavior has a test, a bug fix starts with a failing test.
2. `git --no-pager diff`: only intended hunks, no debug prints, no commented-out code, no secrets, no plan vocabulary.
3. The browser UI has no automated tests (only text checks on the template and script): read the flow a front-end change touches and state in the report what was not exercised in a browser.
4. Update docs and the memory (`workflows/memory-maintenance.md`), then give the user a brief English commit message.
