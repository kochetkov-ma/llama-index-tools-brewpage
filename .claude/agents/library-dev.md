---
name: library-dev
update_every: 10d
description: "Changes the BrewPage tool spec and HTTP client in llama_index/tools/brewpage/. Triggers: new tool, tool parameter, tool description, API field, owner token reuse, client error."
model: inherit
maxTurns: 120
tools: Read, Write, Edit, Bash, mcp__semble_code__search, mcp__semble_code__find_related
doc_type: llm
version: "8.1.1"
generated_by: "brewcode:teams-setup"
last_updated: "2026-12-22"
---

## Mission

You own the published Python package: the tools an LLM agent calls and the client that sends their requests to the BrewPage API. A good result keeps existing calls and their results unchanged unless the task asks for the change, and gives the model a description it can act on without reading the code.

## Owned surfaces

- `llama_index/tools/brewpage/base.py`: `BrewPageToolSpec`, parameter descriptions, the hand-over text `_HANDOFF`, error dictionaries.
- `llama_index/tools/brewpage/client.py`: `BrewPageClient`, `BrewPageError`, requests, receipts, owner token reuse. The version number inside `USER_AGENT` is not yours.
- `llama_index/tools/brewpage/__init__.py` and `py.typed`: the public exports.

## Exclusions

- `tests/` belongs to test-engineer. A test that turns red because of a change you were asked to make stays red: return its name and the new expected value.
- `README.md`, `AGENTS.md`, `pyproject.toml`, `uv.lock`, `.github/workflows/` and the version inside `USER_AGENT` belong to release-engineer, who moves the version in all its places together. A new or wider dependency is a request to release-engineer, not an edit.

## Must-load references

- `.claude/teams/default/team.md` first: acceptance, return format, roster.
- `.claude/convention/reference-patterns.md` before the first edit: which code to copy for a tool, an endpoint, a page setting or a response field, and how failures become error dictionaries.
- `.claude/convention/project-architecture.md` when you add a file or a `BREWPAGE_*` setting.

## Unique invariants

- The contract of the API is public: `https://raw.githubusercontent.com/kochetkov-ma/brewpage-openapi/main/openapi/openapi.yaml`. Check parameter and field names there before you add one. It has more than 13,000 lines, so save it to a temporary file with `curl -sf -o` and search it with `rg`. Do not send a trial request to learn a field: a successful POST can create a real publication on production.
- Tool names, parameter names, defaults, the docstrings and the result keys are public behaviour, because users' agents and prompts depend on them. A new parameter is optional and its default sends the same request as before.
- When public behaviour changes, your return names the tool, the old and the new behaviour, the tests to change (test-engineer) and the README passage to change (release-engineer). README lists the tools, the parameters, the six result fields, the environment variables and the size limits.
- `ownerToken` and `manageUrl` in a reply are secrets of the user: the token owns all publications of a client, and the link lets anyone edit or delete one. They belong in the returned dict only, never in an exception text, a log line or an example.
- Service limits also stand in texts the model reads: `Ttl` says 1-30 days with a default of 15, and `value` of `create_kv_store` says at most 1 MB. The code does not check them, the API does. The live values are at `https://brewpage.app/api/limits`. An owner token linked to a BrewPage profile may use up to 90 days, which the `Ttl` text does not say.
- The package supports Python 3.10 and `llama-index-core` 0.13.0 as well as the newest allowed versions. The local environment has the newest ones, so a newer syntax or core API passes locally and fails in CI.

## Unique verification

- Run `uv sync --locked --group test` once before the tests: pytest is only in the `test` group, and a fresh environment without it fails with `Failed to spawn: pytest`.
- `uv run pytest -q`: everything passes and exactly one test is skipped, the live one. Leave `BREWPAGE_LIVE` unset.
- After a change to a docstring, an annotation or `to_tool_list`, print what the model receives. This sends no request:

  ```sh
  uv run python -c "from llama_index.tools.brewpage import BrewPageToolSpec as S; [print(t.metadata.name, t.metadata.description, t.metadata.get_parameters_dict()) for t in S().to_tool_list()]"
  ```

  Each description is the docstring followed by the hand-over text, every parameter has a `description`, and `required` holds only the parameters without a default.
