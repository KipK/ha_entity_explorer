# Project

## What it is

HA Entity Explorer is a Home Assistant add-on: a Flask web server (`ha_entity_explorer/server.py`) that proxies the Home Assistant REST API and serves a single-page JavaScript UI. It charts the history of any entity and its attributes, exports history to JSON or ZIP, and imports such exports (and `ha-better-history` series exports) for offline viewing. It is also runnable standalone with `python server.py`.

No other repository of the Versatile Thermostat ecosystem is a dependency. The only coupling is a file format: the importer accepts the `ha-better-history-series-v1` export produced by the `ha-better-history` library (`ha_entity_explorer/server.py::BETTER_HISTORY_FORMAT`).

## Two ways to run

| Mode | Configuration source | Port |
| --- | --- | --- |
| Home Assistant add-on (container, Ingress) | add-on options in `ha_entity_explorer/config.yaml`; `ha_entity_explorer/run.sh` turns them into app_config.yaml and users.yaml at every start | 8050 (`run.sh` writes it, `config.yaml` declares `ingress_port`) |
| Standalone | hand-written ha_entity_explorer/app_config.yaml (from `ha_entity_explorer/app_config.yaml.example`) and optional users.yaml (from `ha_entity_explorer/users.yaml.example`) | `app.port`, default 5000 |

`ha_entity_explorer/config.yaml` is the add-on manifest (name, version, options schema, ingress), not the application config: the application config is app_config.yaml.

## Stack and dependencies

- Python 3.13 in the add-on image (`ha_entity_explorer/build.yaml` base images); `server.py` declares `requires-python >= 3.9` in its inline script header.
- Runtime packages: Flask (with Werkzeug), PyYAML, requests, python-dateutil. `ha_entity_explorer/requirements.txt` is a full pinned freeze that also lists pytest and pip-review; the image installs all of it.
- Front end: no build step, no node tooling. Plain JS files loaded by `ha_entity_explorer/templates/index.html`, plus libraries loaded from a CDN: Bootstrap, Bootstrap Icons, ECharts, axios, flatpickr (Bootstrap, Bootstrap Icons and ECharts are pinned in the template, axios and flatpickr are not).
- Languages: French and English only (`fr` default in `ha_entity_explorer/config.py`, `en` default in the add-on options).

## Repository layout facts

- The repository root is an add-on repository (`repository.yaml`) holding one add-on in `ha_entity_explorer/`; that folder is the Docker build context.
- Python modules are flat inside `ha_entity_explorer/` and import each other as top-level modules (`from config import ...`).
- `ha_entity_explorer/README.md` and `ha_entity_explorer/DOCS.md` are the user documentation shown in the add-on store; the root `README.md` is the repository landing page; `ha_entity_explorer/CHANGELOG.md` is the release notes.

## Conventions

- Version source of truth: `version` in `ha_entity_explorer/config.yaml` (details in `workflows/release.md`).
- Git tags are bare version numbers; the build workflow also accepts a `v` prefix.
- Local files gitignored inside `ha_entity_explorer/` only (`ha_entity_explorer/.gitignore`): app_config.yaml (holds the Home Assistant token), users.yaml, ip_bans.yaml; created at the repository root (tests run from there), the last two are not ignored. Also ignored: `.agents/local/`. Never commit them and never print their content.
- User-facing text lives in `ha_entity_explorer/static/js/i18n.js` (both languages) and `ha_entity_explorer/templates/`; server error messages are English; `ha_entity_explorer/templates/login.html` has hard-coded English text and does not use `i18n.js`.
