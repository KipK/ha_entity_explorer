# Release

The release steps are also listed in `release_workflow.txt`; the build is defined in `.github/workflows/addon-builder.yaml`. Nothing here is done without an express request from the user: no commit, tag, push or publication on your own.

## Versioning

- Version source: `version` in `ha_entity_explorer/config.yaml` (the add-on manifest). Plain `x.y.z`.
- Git tag: the bare version (`x.y.z`). The build workflow also accepts a `v` prefix and strips it.
- The workflow rewrites `version` in `ha_entity_explorer/config.yaml` from the tag at build time when they differ, so the tag is what ships; keep the committed value equal to the tag anyway.
- The static-asset cache-busting version is read from `config.yaml` by `server.py::_get_addon_version`, which always falls back to `1.0.0` (see `context/pitfalls.md`).

## Changelog

- `ha_entity_explorer/CHANGELOG.md`: one `## x.y.z` section per release, newest first, short bullets. It is the only place that lists changes; other docs describe the current state.

## Steps (user-driven)

1. Edit `ha_entity_explorer/CHANGELOG.md`.
2. Bump `version` in `ha_entity_explorer/config.yaml`.
3. Commit ("Bump version to x.y.z").
4. Tag `x.y.z` and push the tag.
5. Publish the release on GitHub.

Before step 3: `python3 .agents/scripts/check_memory.py`, tests (`workflows/testing.md`), docs up to date (`ha_entity_explorer/README.md`, `ha_entity_explorer/DOCS.md`, options table if options changed).

## Build and publication

- The tag push (pattern `v*` or starting with a digit) runs `Build Add-on`: it logs in to the GitHub container registry and to Docker Hub (repository secrets for the Docker Hub account), then runs the Home Assistant builder action for `aarch64` and `amd64` with `--target ha_entity_explorer --addon`, pushing `ha-entity-explorer-{arch}` (`--image` in the workflow) under the Docker Hub account from the secrets; `image` in `ha_entity_explorer/config.yaml` must name the same images, since Home Assistant pulls it.
- Base images and the extra pip index come from `ha_entity_explorer/build.yaml`; the image recipe is `ha_entity_explorer/Dockerfile` (installs `requirements.txt`, copies the folder to `/app`, starts `run.sh`).
- Users install from the add-on repository (`repository.yaml`) added in Home Assistant; the store reads `ha_entity_explorer/config.yaml`, `README.md`, `DOCS.md`, `CHANGELOG.md` and `icon.png` from the repository.
- The workflow does not run tests and does not create the GitHub release: publishing the release is a manual step.
- A change to the options schema in `config.yaml` also needs the generation block of `run.sh` (see `context/pitfalls.md`); check both before tagging.
