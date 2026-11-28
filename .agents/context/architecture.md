# Architecture

Verified code map. Everything lives in `ha_entity_explorer/` (the add-on folder, also the Docker build context); tests are in `tests/`.

## Modules

| File | Role |
| --- | --- |
| `ha_entity_explorer/server.py` | The whole Flask app: security headers, authentication, IP banning, history processing, all routes, export and import. About 1300 lines; it is a script as well as a module (`if __name__ == '__main__'` starts the server). |
| `ha_entity_explorer/config.py` | `load_config` reads app_config.yaml into `Config` (`HomeAssistantConfig`, `AppConfig`, whitelist, blacklist, safe IPs). `Config.is_entity_allowed` is the single entity filter. `Config.get_public_config` is the only config sent to the browser. |
| `ha_entity_explorer/ha_api.py` | `HomeAssistantAPI`: REST client for Home Assistant (`/api/states`, `/api/history/period/...`), 30 s request timeout, 60 s cache of the states list, `HomeAssistantAPIError` for every failure. |
| `ha_entity_explorer/run.sh` | Add-on entrypoint: reads add-on options with bashio, detects the Supervisor URL, writes app_config.yaml and users.yaml (passwords hashed), then `exec python3 -u server.py`. |
| `ha_entity_explorer/config.yaml`, `build.yaml`, `Dockerfile` | Add-on manifest and options schema, base images, image build. |
| `ha_entity_explorer/templates/index.html` | Main page: layout, modals, CDN libraries, and `window.APP_ROOT` (Ingress prefix). |
| `ha_entity_explorer/templates/login.html` | Login page with its own inline CSS. |
| `ha_entity_explorer/static/js/main.js` | All front-end logic (about 1600 lines, one file, global functions). |
| `ha_entity_explorer/static/js/i18n.js` | `translations` (fr, en), `t(key)`, `setLanguage`, `data-i18n*` attribute handling. |
| `ha_entity_explorer/static/css/style.css` | Application styles. |

## Request pipeline (`server.py`)

- WSGI stack, outermost first: `ProxyFix` (one proxy hop for for/proto/host/prefix) -> `IngressMiddleware` (copies `X-Ingress-Path` into `SCRIPT_NAME`) -> Flask. `add_security_headers` (`after_request`) sets `nosniff`, `X-Frame-Options` and the CSP.
- `login_required`: auth is disabled when `load_users()` returns nothing; otherwise `session['user']` must exist, else a redirect to `/login`. `load_users` re-reads users.yaml on every call.
- Every route taking an entity id calls `validate_entity_access` (403 when `Config.is_entity_allowed` says no). `/api/entities` filters the list the same way.
- `login` route: bans by client IP after `MAX_LOGIN_ATTEMPTS` failures (`ban_ip` appends to ip_bans.yaml, `load_banned_ips` re-reads it per login request); `safe_ips` entries (IPs or CIDR) are never banned. The `next` redirect target must have no scheme and no host.

## Routes

| Route | Handler | Source of data |
| --- | --- | --- |
| `GET /`, `/login`, `/logout` | `index`, `login`, `logout` | templates |
| `GET /api/config` | `get_app_config` | `Config.get_public_config` |
| `GET /api/entities` | `list_entities` | `HomeAssistantAPI.get_entities_summary` |
| `GET /api/history/<entity_id>` | `get_entity_history` | live HA history, then `process_climate_history` or `process_generic_history` |
| `GET /api/details/<entity_id>` | `get_entity_details` | live HA, +-5 min window around a timestamp, closest entry |
| `GET /api/attribute-history/<entity_id>` | `get_attribute_history` | live HA, dotted key path into `attributes` |
| `GET /api/history-range/<entity_id>` | `get_history_range` | `HomeAssistantAPI.get_available_history_range`; no caller in `static/js/main.js` |
| `GET /api/export/entity/<entity_id>`, `/api/export/attribute/<entity_id>` | `export_entity_history`, `export_attribute_history` | live HA; JSON or ZIP (`zip` defaults to true) |
| `POST /api/import` | `import_history` | uploaded JSON or ZIP, then `process_imported_json_data` |
| `DELETE /api/import/<import_id>` | `delete_import` | drops the cached import |
| `GET /api/details/imported/<import_id>`, `/api/imported/attribute-history/<import_id>` | `get_imported_details`, `get_imported_attribute_history` | the in-memory import |

## Import formats (`process_imported_json_data`)

The format is detected from the content, not the file name:

| Detected by | Kind | Handling |
| --- | --- | --- |
| dict with `format == "ha-better-history-series-v1"` | multi-series | `process_better_history_series_data` validates every field and rebuilds a normalized structure; invalid points are dropped, structural errors return 400 |
| list whose first item has `value` and `timestamp` | attribute export | passed through as timestamps and values |
| list whose first item has `attributes` and `entity_id` | entity export | raw list cached in `imported_data_cache[import_id]`, then processed like live history |

Export shapes written by the server: entity export is the raw HA history list with a `timestamp` field added to each entry; attribute export is `[{timestamp, value}]`. These shapes are what the importer recognizes: change both together.

## Front end flow (`static/js/main.js`)

- `init` sets `axios.defaults.baseURL` from `window.APP_ROOT`, loads `api/config`, builds the date pickers, loads entities, wires events, then the chart and sidebar.
- Chart renderers by data kind: `renderClimateChart`, `renderNumericChart`, `renderTextChart`, `renderImportedSeriesChart` (ECharts). A click on the chart calls `fetchDetails` and shows attributes (`displayAttributes`, navigable by dotted path); `showAttributeHistory` opens the attribute modal chart.
- Live vs imported: `currentImportId` set means "imported session"; the same UI then calls the `.../imported/...` routes instead of the live ones. The import id is released with `DELETE api/import/<id>` when the selection is cleared and on `pagehide`.
- Export is a plain download: `exportData` builds the URL and calls `window.open`.
- Sidebar width and collapse state are kept in `localStorage`.

## Where do I change X

| Change | Where |
| --- | --- |
| New API route | `ha_entity_explorer/server.py` (decorate with `login_required`, call `validate_entity_access` when it takes an entity id), a test in `tests/` |
| Another processed entity type | `process_climate_history` / `process_generic_history` in `server.py`, the matching `render*Chart` in `main.js` |
| New import format | `process_imported_json_data` in `server.py` (+ a `handle*Import` function in `main.js`), `tests/test_history_import.py` |
| Home Assistant query options | `HomeAssistantAPI.get_history` in `ha_entity_explorer/ha_api.py` |
| New application setting | `AppConfig` and `load_config` in `config.py`; `ha_entity_explorer/app_config.yaml.example`; for the add-on also `options` and `schema` in `ha_entity_explorer/config.yaml` and the generation block in `run.sh`; `DOCS.md` options table |
| New UI string | both languages in `static/js/i18n.js`, then `data-i18n*` attribute or `t(...)` |
| Allowed external script or style source | CSP string in `server.py::add_security_headers`, and the tag in `templates/index.html` |
| Release | `workflows/release.md` |

## Large files

`ha_entity_explorer/server.py` (about 1300 lines) and `ha_entity_explorer/static/js/main.js` (about 1600 lines) are single files by design of the project; read them by function (grep the `def` / `function` lines first).
