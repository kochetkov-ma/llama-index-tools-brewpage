---
id: M-REL-NETWORK-ERRORS
title: "Release in the next round: network failures come back as error dicts"
status: todo
priority: P2
owner:
epic:
spec: none
created: 2026-12-23
closed:
note:
---

## Context
Owner's decision: no release now, but it has to be made in the next release round.
Waits since v0.2.1: bdb5043 (PR #8). All four tools return httpx timeouts, connection errors and unreadable answers as `{"error": ...}` instead of raising; the README sentence about it reaches the PyPI page with the same release.
For whom: everyone who installs from PyPI. Until then such a failure leaves the tool as an exception in their agent.
Not waiting: cf89151 and 72f128f, Claude Code setup only.
Start only when the owner asks for this release. Rules and commands: `.claude/agents/release-engineer.md`.

## Acceptance
- [ ] S1 `git log v0.2.1..origin/main` read again; later commits that users need are added here
- [ ] S2 New version in all four places: `pyproject.toml` and `uv.lock` (`uv version X.Y.Z`), `USER_AGENT` in `client.py`, the `pip install` line in `README.md`
- [ ] S3 `uv sync --locked --group test`, `uv run pytest -q` (only the live test skipped), `uv build` pass; the pull request is merged and the CI of `main` is green
- [ ] S4 Tag `vX.Y.Z` pushed on that commit; `release.yml` is green after the owner approved the `pypi` environment
- [ ] S5 PyPI shows the new version; installed from PyPI in a clean environment, a tool with a refused connection returns `{"error": "BrewPage request failed: ConnectError"}`
- [ ] S6 GitHub Release for the tag names the change
