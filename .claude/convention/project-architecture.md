---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Project architecture

## Where things live

| Surface | Path | Note |
|---|---|---|
| Namespace package | `llama_index/tools/` | no `__init__.py` here or in `llama_index/`: llama-index-core installs into the same package, and such a file can hide one of the two |
| `BREWPAGE_*` settings | `llama_index/tools/brewpage/client.py::BrewPageClient.__init__` | the only place that reads them; an argument wins, an empty one falls back to the variable |

## Build, generated code, migrations

| What | Path | Trap |
|---|---|---|
| Version bump | `pyproject.toml` | four places move together: also `uv.lock`, `llama_index/tools/brewpage/client.py::USER_AGENT` and the `pip install` line in `README.md`; no check compares the last two |
| Release | `.github/workflows/release.yml` | a manual run on a branch skips the tag check; only the settings of the GitHub environment `pypi` (tags `v*.*.*`, approval) stop its PyPI job, and they are not in the repository |
| Wheel test in CI | `.github/workflows/ci.yml` | copies only `tests/` next to the installed wheel: a path from the test to another project file, such as `parents[1]`, finds nothing there; a new test package goes into `pyproject.toml` and into the `uv pip install` line here |

## Deliberate deviations

| Path | Why it stays |
|---|---|
| `pyproject.toml` | `llama-index-core` and `httpx` are ranges, not exact pins: an exact pin blocked users on current core versions (fixed in 0.2.1); CI tests the lowest and the highest allowed versions |
