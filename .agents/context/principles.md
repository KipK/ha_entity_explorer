# Principles (binding)

Rules stated by the maintainers. An agent that finds a task conflicting with one of them stops and asks. The user may waive a rule for one task; it applies again once that task is done.

## Architecture

- **Read-mostly and safe.** The add-on handles a Home Assistant token and user credentials: never log or expose them, keep authentication on every route, and validate imported data before writing anything.
- **Entity access goes through one filter.** Every route taking an entity id calls `validate_entity_access`, and the entity list is filtered by `Config.is_entity_allowed`; no route reading live Home Assistant data skips them (`ha_entity_explorer/server.py`).
- **Only `HomeAssistantAPI` talks to Home Assistant.** The browser never calls Home Assistant and never receives the token; the only configuration sent to it is `Config.get_public_config` (`ha_entity_explorer/ha_api.py`, `ha_entity_explorer/config.py`).
- **Export and import are one format.** The shapes written by the export routes are the shapes the importer recognizes; change both together (`process_imported_json_data`).
- **Ingress-safe URLs.** Front-end requests are relative or built from `window.APP_ROOT`; never absolute `/api/...` paths.
- **One mechanism per job.** Reuse the existing module or helper instead of a parallel path doing the same thing.

## Code quality

- Simple, readable code that a non-specialist can follow. Clear names, small functions, early returns.
- English comments and docstrings on public functions, classes and components; they explain intent and constraints, not history.
- Elegant solutions only: fix the root cause; no shortcut taken because it is easier (swallowed errors, special-case flags, test-only branches, copy-paste, sleeps to dodge races).
- Think about performance: bounded memory and request time on large histories, no blocking work that freezes the server for other users.
- Types on new code; named constants, no magic numbers.

## Process

- Plan before coding; the user validates the plan of a non-trivial task (`workflows/task-lifecycle.md`).
- Proceed step by step; validate each step before the next.
- Change only what the task requires; re-read the diff after each edit.
- No commit, push, tag or publish without an express request.
- Evidence before claims: say what was verified and how; mark the rest "unverified".
- Token economy: grep and partial reads, the cheapest adequate sub-agent, concise answers.

## Documentation

- Docs describe the current state only, as if never published; only release notes and the changelog list changes.
- A user-visible change updates the README and the docs in the same change set.

## Repository hygiene

- Nothing private or install-specific in versioned files: no plan or review references, people names, credentials, private URLs, real entity ids, absolute or machine paths.
- Commit messages are brief, informative, in English, without links or file paths.
