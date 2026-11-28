# Pitfalls

Durable traps that cost time and will bite again. One bullet each, by theme. Remove a bullet when the code no longer has the trap.

## Authentication and access

- Authentication is off when `load_users()` finds no users (users.yaml missing, empty or unreadable: errors are printed and swallowed). A broken users.yaml therefore opens the whole app. Check `ha_entity_explorer/server.py::login_required` before changing how users load.
- `login_required` answers unauthenticated API calls with a 302 redirect to `/login`, not a 401: the front end sees an HTML page, not JSON.
- The whitelist/blacklist is enforced per route by calling `validate_entity_access` (and in `list_entities`). A new route that takes an entity id and forgets the call bypasses the filter. The imported-data routes (`/api/details/imported/...`, `/api/imported/attribute-history/...`) take no entity id and apply no filter: imported content is user supplied, not read from Home Assistant.
- `Config.is_entity_allowed`: a non-empty whitelist wins and the blacklist is then ignored; patterns are `fnmatch` patterns, so `*` also matches `.` and `/`.
- The failed-login counter `login_attempts` is an in-process dict: it resets on restart and is shared by all tests of a pytest run. The ban list is persisted in ip_bans.yaml, relative to the working directory, and nothing in the code writes to the mapped `config` folder, so in the add-on the bans live only as long as the container filesystem.
- Client IP for bans and `safe_ips` is `request.remote_addr` after `ProxyFix(x_for=1)`: behind Ingress it is the address forwarded by the Supervisor proxy, and `run.sh` adds the two Supervisor addresses to `safe_ips` so the proxy itself is never banned. A different proxy chain changes what is seen.
- Even for a safe IP, the fifth failed login still aborts with 403 (the ban is skipped, the abort is not).
- users.yaml and ip_bans.yaml are opened with relative paths: they live in the process working directory, which is `/app` in the add-on and wherever the server was started standalone.
- `run.sh` hashes the add-on `auth_users` passwords on each start and deletes users.yaml when none are configured. Standalone, `migrate_passwords` hashes plain text entries only under `__main__`; importing `server` (tests, WSGI) does not run it, and `check_password_hash` on a plain text entry never matches.

## Secrets

- app_config.yaml holds the Home Assistant token and the session secret key; it is gitignored. Never print it, copy it into docs or tests, or send it to the browser: `Config.get_public_config` is the only config exposed, keep it free of the token.
- `ha_entity_explorer/ha_api.py::_request` prints every requested URL and the body of 401 and 404 answers. It does not print the token; keep it that way when adding logging.
- `server.py` raises at import when no `secret_key` is configured unless `FLASK_DEBUG=true`, in which case a fixed development key is used: never rely on that outside local debugging.

## Home Assistant API

- Home Assistant enables `minimal_response` and `no_attributes` by the mere presence of the query parameter, whatever its value. `HomeAssistantAPI.get_history` therefore omits them when disabled; sending `0` would turn them on (covered by `tests/test_history_export.py`).
- The charts and the attribute explorer need attributes: every route that feeds them passes `minimal_response=False`. `significant_changes_only` defaults to false so attribute-only state changes stay in the history.
- `get_states` caches the whole states list for 60 s, so a new entity appears in the entity list after at most a minute.
- `HomeAssistantAPI.get_history` returns only the first list of Home Assistant's list-of-lists answer: it is written for a single entity.
- Time handling mixes naive `datetime.now()` (server local time, used for defaults) with aware datetimes parsed from the browser's ISO strings.

## Import and export

- `imported_data_cache` is one global dict of raw imported lists, keyed by a random import id, with no size limit, no expiry and no owner: any logged-in user can read any import id, memory is freed only by `DELETE /api/import/<id>` (called by the front end on clear and on `pagehide`). Large uploads are held whole in memory; no `MAX_CONTENT_LENGTH` is set.
- ZIP import accepts exactly one `.json` member and reads it fully; the path check only looks for `..` and a leading slash, the member is never extracted to disk.
- Importer detection looks only at the first element of a list (`value`+`timestamp`, or `attributes`+`entity_id`), and a first element that is neither a dict nor a string (a number, null) raises inside `process_imported_json_data` (reported as a 500 by `import_history`).
- Export file names are built from the entity id and the raw `key` query value, unquoted in `Content-Disposition`.
- The export and import shapes are two halves of one format: an entity export is the raw history plus `timestamp`, an attribute export is `[{timestamp, value}]`. Changing one without the other breaks round trips.

## Front end and Ingress

- Behind Ingress the app is served under a prefix. All fetch URLs must be relative (`api/...`) with `axios.defaults.baseURL` set from `window.APP_ROOT`, or built from `window.APP_ROOT` (`exportData`, the `pagehide` request). An absolute `/api/...` path works standalone and breaks in the add-on.
- The CSP in `server.py::add_security_headers` lists the CDN host and allows inline scripts and styles; a new external source (script, style, font, image) is blocked until it is added there. The page needs internet access to the CDN to load at all.
- `server.py::_get_addon_version` uses `yaml` before the module-level `import yaml` further down: the call raises, is swallowed by `except Exception`, and the version used for static-asset cache busting is always the fallback `1.0.0`.
- `main.js` handlers used from inline `onclick` attributes must be exported on `window` (end of the file); a function that is not exported fails with a ReferenceError in the browser console.
- Language is chosen server-side (`app.language`) and applied after `api/config` loads; strings missing in a language fall back to English, then to the key itself (`t` in `i18n.js`).

## Add-on runtime

- Two port conventions: standalone default is 5000 (`config.py`), the add-on is 8050 (written by `run.sh`, declared in `config.yaml` as port and `ingress_port`). Change them together.
- The add-on image runs the Flask development server (`app.run`), not a production WSGI server; `FLASK_DEBUG` must stay unset in the add-on.
- Add-on options become app_config.yaml only through `run.sh`: a new option needs `config.yaml` (`options` and `schema`) and the generation block in `run.sh`, otherwise the user setting is silently ignored.
- Python executes the config-generation snippets of `run.sh` through shell interpolation of option values (`'${LANGUAGE}'`); option values containing quotes would break them. Options with a closed `list(...)` schema (`language`, `log_level`) are safe; free text is not.
- `log_level` is read by nothing in the Python code (verified by grep): it is an add-on option only.

## Tests

- Importing `ha_entity_explorer.server` runs `load_config()` at import time: it needs a readable app_config.yaml and exits the process (`sys.exit`) when it is missing. See `workflows/testing.md`.
- Tests that hit routes patch `ha_entity_explorer.server.load_users` (to `{}`) to disable authentication, and patch `ha_entity_explorer.server.ha_api.get_history` instead of calling Home Assistant.
