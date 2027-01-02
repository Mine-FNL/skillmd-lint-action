<div align="center">

# 🩺 skillmd-lint-action

**Lint every `SKILL.md` in CI — frontmatter, trigger phrases, spec compliance — before it reaches `main`.**

The official GitHub Action for [`skillmd-lint`](https://github.com/Mine-FNL/skillmd-lint):
11 error rules + 22 warning rules, offline, no API key.

[![CI](https://github.com/Mine-FNL/skillmd-lint-action/actions/workflows/ci.yml/badge.svg)](https://github.com/Mine-FNL/skillmd-lint-action/actions)
[![action](https://img.shields.io/badge/action-v1.0.1-blueviolet)](https://github.com/Mine-FNL/skillmd-lint-action/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

⭐ **[Star this repo](https://github.com/Mine-FNL/skillmd-lint-action)** if it saves you time — stars are how other `SKILL.md` authors find it.

</div>

---

## Quick start

```yaml
# .github/workflows/skill-lint.yml
name: skill-lint
on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest # Linux only — this is a Docker container action
    steps:
      - uses: actions/checkout@v4
      - uses: Mine-FNL/skillmd-lint-action@v1
        with:
          path: . # repo root that contains skills/
```

The action installs the pinned `skillmd-lint` wheel from its GitHub release in a
fresh `python:3.12-slim` container, lints the requested path, writes a step
summary, and exits non-zero when the linter reports an error.

> **Pick `path` carefully.** The linter accepts three shapes, and the action
> forwards exactly **one** path:
>
> | You pass | It lints |
> |---|---|
> | `path: skills/api-pagination/SKILL.md` | that one file |
> | `path: skills/api-pagination` | that skill folder |
> | `path: .` | a root `SKILL.md` plus every `skills/<name>/SKILL.md` |
>
> Only a folder literally named `skills` is walked, and only one level deep —
> `skills/<name>/<sub>/SKILL.md` and `my-skills/` are not picked up. The default
> `skills/` resolves only when that folder itself holds a `SKILL.md` (or a nested
> `skills/`), so for the common `skills/<name>/SKILL.md` layout pass `.` —
> pointing at `skills/` itself exits `1` with `W007: nothing to lint`. Globs
> (`skills/*/`) and space-separated lists are **not** expanded.

## Why

`SKILL.md` is the open Agent Skills format ([agentskills.io](https://agentskills.io)):
a folder with `SKILL.md` at its root, whose YAML frontmatter declares a required
`name` and `description` plus optional `license`, `compatibility`, `metadata`,
and `allowed-tools`. `skillmd-lint` checks those and the common extensions
skills add on top (`tags`, `version`, `skill_type`, `token_budget`,
`base_skill`, `version_notes`).

- **11 error rules block the job** — missing/invalid frontmatter, `name` not
  lowercase kebab-case or over 64 chars, reserved-word collisions, `description`
  missing/over 1024 chars or containing XML tags, duplicate `tags`, non-string `version`.
- **22 warning rules only report** — missing positive/negative trigger phrases,
  frontmatter key typos, thin or bloated bodies, tab indentation, placeholder
  descriptions, unrecognised `skill_type`, invalid semver, and more. They never
  fail the job unless you set `strict: true`.

Run `skillmd-lint --list-rules` for the full table.

## Inputs

| Name               | Required | Default   | Description |
|--------------------|----------|-----------|-------------|
| `path`             | no       | `skills/` | **One** path to lint: a `SKILL.md` file, a skill folder, or a folder containing `skills/`. Globs and multi-path lists are not expanded. |
| `strict`           | no       | `false`   | Treat warnings as errors (exit `1` on any warning). Must be exactly `true`. |
| `fail-on-warnings` | no       | `false`   | Alias for `strict`; either input at `true` enables strict mode. |
| `version`          | no       | `1.5.0`   | `skillmd-lint` version to install. It must have a wheel asset on its GitHub release (`1.1.0`, `1.1.2`, `1.3.0`, `1.4.0`, `1.5.0` today). **Pin this in production.** |
| `extra-args`       | no       | `""`      | Extra args passed through to `skillmd-lint`, split on whitespace (e.g. `"--format github --schema"`). Non-human `--format` values disable the outputs below. |
| `index-url`        | no       | `""`      | PEP 503 index URL for `pip install`; takes precedence over the release wheel. The index must host `skillmd-lint`. |

`skillmd-lint` is **not published on PyPI**, so the built-in PyPI fallback
cannot succeed: a version without a release wheel (an unreleased tag, or a
release published without assets) fails the job unless your `index-url`
serves it.

## Outputs

| Name       | Description |
|------------|-------------|
| `errors`   | Number of error-level findings (parsed from the default human output). |
| `warnings` | Number of warning-level findings (parsed from the default human output). |

Under `strict`, warnings are printed as errors and counted in `errors`.
With `--format json` or `--format github` both outputs report `0`, because
the counts are grepped from the human format. Nothing is written at all when
`path` doesn't exist — that step fails with exit `2`.

```yaml
      - uses: Mine-FNL/skillmd-lint-action@v1
        id: lint
        with:
          path: .
      - run: echo "had ${{ steps.lint.outputs.errors }} errors"
```

## Examples

### Strict mode (warnings block)

```yaml
      - uses: Mine-FNL/skillmd-lint-action@v1
        with:
          path: .
          strict: "true"
```

### Inline PR annotations

The default human format emits plain annotations, so findings show up in the run
log and the annotations panel without a file or line. For annotations attached to
the offending lines in the PR diff, ask the linter for its GitHub format:

```yaml
      - uses: Mine-FNL/skillmd-lint-action@v1
        with:
          path: .
          extra-args: "--format github"
```

This trades away the `errors` / `warnings` outputs and the step-summary counts,
which all read `0` in that mode.

### JSON output

```yaml
      - uses: Mine-FNL/skillmd-lint-action@v1
        with:
          path: .
          extra-args: "--format json"
```

Useful for machine-readable logs; the outputs and the action's own annotations
are unavailable in this mode.

### Schema validation on top of the rule engine

```yaml
      - uses: Mine-FNL/skillmd-lint-action@v1
        with:
          path: .
          extra-args: "--schema"
```

### Pin a specific skillmd-lint version

```yaml
      - uses: Mine-FNL/skillmd-lint-action@v1
        with:
          path: .
          version: 1.5.0
```

### Private index

```yaml
      - uses: Mine-FNL/skillmd-lint-action@v1
        with:
          path: .
          index-url: https://your-internal-pypi.example.com/simple/
```

The index has to serve `skillmd-lint` itself — mirroring public PyPI is not
enough while the project is unpublished there.

## Exit codes

| Code  | Meaning |
|-------|---------|
| `0`   | No errors (warnings allowed unless `strict`). |
| `1`   | At least one error, or a warning under `strict` — also `W007` when the path held nothing to lint. |
| `2`   | The `path` input doesn't exist in the workspace, **or** `extra-args` contains a flag the linter rejects. |
| other | Install failure (`pip`), e.g. a `version` with no release wheel. |

## Runner support

This is a Docker container action, so it runs on **Linux runners only** —
GitHub-hosted `ubuntu-*` or a self-hosted Linux runner with Docker. macOS and
Windows runners cannot execute it.

## Companion projects

- **[Mine-FNL/skillmd-lint](https://github.com/Mine-FNL/skillmd-lint)** — the Python package this action wraps.
- **[Mine-FNL/LLM-Skill-Factory-Tool](https://github.com/Mine-FNL/LLM-Skill-Factory-Tool)** — author + validate + measure skill loops.

## License

MIT — see [LICENSE](LICENSE).