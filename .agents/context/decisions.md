# Decisions

Adopted and rejected approaches, and why. Only what the code, the add-on files and the user documentation demonstrate. Do not re-propose a rejected item without new evidence.

## Adopted

| Decision | Reason / evidence |
| --- | --- |
| One Flask app in one module, flat Python modules, no package | Small add-on; the Docker context is the add-on folder and modules import each other as top-level names (`ha_entity_explorer/Dockerfile`, `from config import load_config`). |
| Server proxies Home Assistant; the browser never sees the token | `Config.get_public_config` exposes only language, default days and the Home Assistant URL; every Home Assistant call is made by `ha_api.py`. |
| Home Assistant access from the add-on uses the Supervisor token and an internal URL | `run.sh` probes the Core proxy first and falls back to the Supervisor URL; `homeassistant_api: true` in `config.yaml`. |
| Local authentication is optional and file based (users.yaml) | No users configured means no login (`ha_entity_explorer/DOCS.md`); `auth_users` in the add-on options turns the login on. Passwords are stored hashed (`werkzeug.security`), plain text entries are migrated at standalone startup. |
| IP banning after 5 failed logins, with a `safe_ips` allow list | Stated purpose in `ha_entity_explorer/DOCS.md` is brute-force protection; localhost is always safe (`config.py::load_config`). |
| Whitelist OR blacklist, whitelist wins | One simple rule, documented in `ha_entity_explorer/DOCS.md`; `fnmatch` wildcards such as `climate.*`. |
| Open redirects blocked on login | `next` is accepted only without scheme and host; covered by `tests/test_invariant_server.py`. |
| Security headers on every response, CSP limited to self and one CDN host | `server.py::add_security_headers`; inline scripts and styles stay allowed because the templates use them. |
| Front end without a build step; libraries from a CDN | No node tooling in the repository; the page is plain JS plus Bootstrap, ECharts, axios, flatpickr. |
| Server-side processing of history into chart-ready arrays | `process_climate_history` and `process_generic_history` return parallel `timestamps` / value arrays so the browser plots them directly; climate entities get a dedicated chart (current, setpoint, exterior temperature, heating state). |
| Attribute explorer works on dotted key paths | Nested attributes (for example a sub-dictionary of a thermostat) are reached with `key.split('.')` in the live, export and imported variants alike. |
| History requests always ask for full attributes; `significant_changes_only` is opt-in | Attribute-only changes are part of the data users want to chart and export; the UI checkbox is off by default (`tests/test_history_export.py`). |
| Export is JSON or ZIP, ZIP by default | Smaller downloads; `zip=false` gives plain JSON. Entity export keeps the raw Home Assistant entries and adds a `timestamp` field so it can be re-imported. |
| Import detects the format from content and validates `ha-better-history-series-v1` strictly | The multi-series format is rebuilt field by field (types, ranges, finite numbers, allowed line modes) and bad points are dropped rather than trusted (`process_better_history_series_data`). |
| Imported data is kept server-side in memory and referenced by a random id | Detail and attribute-history lookups on an import reuse the raw entries; freed by an explicit `DELETE` from the browser. |
| Two UI languages, French and English, in one `translations` object | `i18n.js`; language comes from the server configuration, not from the browser. |
| Ingress support through `X-Ingress-Path` and relative URLs | The add-on is opened from the Home Assistant sidebar (`ingress: true`). |
| Releases are Git tags that trigger the Home Assistant builder | `.github/workflows/addon-builder.yaml` builds `aarch64` and `amd64` images; see `workflows/release.md`. |

## Rejected (visible in the code)

| Item | Why |
| --- | --- |
| Sending `minimal_response` or `no_attributes` with value `0` | Home Assistant enables them by presence; they are omitted when off (`significant_changes_only` is always sent as `0` or `1`). |
| Configuration files with the token committed | app_config.yaml is gitignored; only `.example` files are versioned. |
