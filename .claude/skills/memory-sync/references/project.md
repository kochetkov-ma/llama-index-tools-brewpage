---
claude_line: "CLAUDE.md"
doc_type: llm
generated_by: "brewdoc:memory-sync-setup"
last_updated: "2026-12-22"
files_cksum: "writer.md:2068134966 checker.md:3712371119 docs-guide.md:2333789094 memory-guide.md:140935594 agent-audit.md:2171476681 prompting-guide.md:1497128404 hard-sync.md:1296415813 verify.sh:2827807113 SKILL.md:2379782963"
---
# What /memory-sync knows about this project

Documentation: context only
Language: English; other languages only as trigger words in descriptions
Emphasis: none

## Files

The first row that matches a file counts; a file without a row is edited by `general-purpose`.

| Files | Treatment | Owner | Why |
|---|---|---|---|
| `AGENTS.md` | edit | release-engineer | owns the guides |
| `CLAUDE.md` | edit | release-engineer | stays a pointer to `AGENTS.md`, plus the line of this skill |

## Facts

| Claim | How to verify |
|---|---|
| Version, the same in four places | `grep -nE '^version = ' pyproject.toml; grep -n -A1 '^name = "llama-index-tools-brewpage"' uv.lock; grep -n '^USER_AGENT' llama_index/tools/brewpage/client.py; grep -n '^pip install' README.md` |
| Names of the tools | `grep -n 'spec_functions = ' llama_index/tools/brewpage/base.py` |
| Names of the settings `BREWPAGE_*` and the only file that reads them | `grep -rnoE 'environ.get\("[A-Z_]+"\)' llama_index` |
| Exceptions that become `{"error": ...}` | `grep -n 'except ' llama_index/tools/brewpage/base.py` |
| Limits stated in tool descriptions | `grep -nE '1-30 days\|15-day\|max 1 MB' llama_index/tools/brewpage/base.py` |
| Runtime dependency ranges | `grep -nE '^ +"(llama-index-core\|httpx)' pyproject.toml` |
| Python range | `grep -n '^requires-python' pyproject.toml` |
| pytest pin, the same in both files | `grep -n 'pytest==' pyproject.toml .github/workflows/ci.yml` |
| Python versions and resolutions tested in CI | `grep -n 'resolution: ' .github/workflows/ci.yml` |
| CI commands | `grep -nE 'run: uv ' .github/workflows/ci.yml` |
| Files whose change alone starts no CI run on `main` | `grep -n 'paths-ignore' .github/workflows/ci.yml` |
| Tag pattern that starts the PyPI release | `grep -n 'tags:' .github/workflows/release.yml` |
| Switch of the live test | `grep -nE 'BREWPAGE_LIVE\|mark.live' tests/test_tools.py` |
| Test helpers that the convention names | `grep -nE '^(def _\|class _\|HANDOFF)' tests/test_tools.py` |

## House rules

| What | Rule |
|---|---|
| Public repository | no home folder path, e-mail address, private project, server, owner token or management link in any file |
| Convention documents | every row names a `path::symbol` that exists; no line numbers |
| Agents of `.claude/teams/default/team.md` | keep the six headings of the profiles; after an edit run `claude plugin validate .claude/agents` |
