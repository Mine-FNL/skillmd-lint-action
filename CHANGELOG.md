# Changelog

All notable changes to `skillmd-lint-action` are recorded here.

## [Unreleased]

### Changed

- Default `version` input bumped to `1.5.0` to match the current
  skillmd-lint release, which ships a wheel asset. The `action.yml` default
  and description example, the `entrypoint.sh` fallback, the README input
  table, example and list of versions with wheels, and the fixture job in
  `test.yml` all follow. The README no longer claims v1.5.0 lacks a wheel.
- CI runs on the repo-scoped self-hosted macOS runner (`self-hosted`, `macOS`,
  `ARM64`, `skillmd-action-ci`) instead of `ubuntu-latest`. `shellcheck`,
  `actionlint`, and `hadolint` now run from pinned, SHA-256-verified
  macOS/ARM64 binaries rather than Docker images.
- The fixture job no longer runs the action through `uses: ./`: Docker container
  actions cannot execute on macOS runners. It invokes `entrypoint.sh` directly
  with the same argument vector `action.yml` builds, on a Python 3.12 venv made
  from a local interpreter — `actions/setup-python` needs a writable
  `/Users/runner/hostedtoolcache`, which this runner does not provide.
  Consequences: the workflow is renamed `build` → `test`, and the Docker image is
  no longer built in CI — `hadolint` still lints the Dockerfile.

### Fixed

- README claims that did not match the action's verified behavior: `path`
  takes a single path and the `skills/` walk rules, annotation and output
  caveats for non-human `--format` values, the PyPI fallback that cannot
  succeed, exit codes `1`/`2`, the spec's frontmatter fields, warnings not
  blocking without `strict`, and Linux-only runner support. The first screen
  gained a sharper value prop and a star CTA. `action.yml` input descriptions
  were aligned to match.

## [1.0.1] — 2026-09-20

### Fixed

- The Dockerfile now uses a static `python:3.12-slim` base image. GitHub
  does not interpolate `${{ inputs.* }}` inside a Dockerfile, so the
  previous `FROM python:${{ inputs.python-version }}-slim` could never
  build. The `python-version` input was removed with it.
- Default `version` input bumped to `1.4.0` to match the current
  skillmd-lint release.
- The action now installs the pinned `skillmd-lint` wheel from the
  matching GitHub release asset, falling back to PyPI. `index-url`
  still overrides both.
- CI: `test.yml` used expressions in `uses:`, which GitHub rejects
  before any job starts; it now exercises the Docker action via
  `uses: ./` with output assertions. `ci.yml` now runs the official
  hadolint action and a plain `docker run` for actionlint.

## [1.0.0] — 2026-09-17

### Added

- **Composite-action-style Docker action** that installs
  [`skillmd-lint`](https://github.com/Mine-FNL/skillmd-lint) in a fresh
  Python container and lints the requested path.
- **Seven inputs**:
  - `path` (default `skills/`)
  - `strict` — treat warnings as errors
  - `fail-on-warnings` — alias for `strict`
  - `version` — skillmd-lint version to install (default `1.1.0`)
  - `python-version` — Python version (default `3.12`)
  - `extra-args` — pass-through to the CLI (e.g. `--format github --schema`)
  - `index-url` — PEP 503 index URL for `pip install`
- **Two outputs**: `errors` and `warnings` counts.
- **GitHub Actions annotations**: each finding is emitted as `::error` /
  `::warning` for inline PR display.
- **Step summary**: friendly Markdown block on the run summary page.
- **Test fixtures** (`valid`, `warnings`, `invalid`) and a CI workflow that
  builds the image and exercises each fixture.
- **CI workflow** with `shellcheck` for `entrypoint.sh` and `hadolint` for
  `Dockerfile`.