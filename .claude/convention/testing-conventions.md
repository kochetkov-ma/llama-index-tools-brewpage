---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Testing conventions

## Bases and helpers

| Need | Copy from | Trap |
|---|---|---|
| Test of a tool | `tests/test_tools.py::test_api_error_becomes_tool_message` | go through `to_tool_list()`, as 5 of 6 tests do, and read `.call(...).raw_output`; a direct method call skips the schema and the description |
| Mocked API | `tests/test_tools.py::_recording_client` | always has owner `tok-1` and namespace `my`, so it cannot show a first call without a token; compare the whole `seen` list, it also proves the number of requests |
| Reply and expected result | `tests/test_tools.py::_api_reply` | `managementLink` without a key is there on purpose; call `_result(None)` unless the reply adds `manageUrl` |
| First call without a token, parallel calls | `tests/test_tools.py::_ConcurrentOwnerClient` | remove `BREWPAGE_OWNER_TOKEN` with `monkeypatch.delenv`; order the threads with `Barrier`, never with sleeps |
| Text of tool descriptions | `tests/test_tools.py::HANDOFF` | a second copy of `_HANDOFF`, so a changed text fails the test; change both, do not import it |
| Live test | `tests/test_tools.py::test_live_private_markdown_page` | needs the `live` marker AND the `skipif` on `BREWPAGE_LIVE`: the marker alone does not stop a plain `pytest` run; pass the receipt straight to `_live_shape` and assert on the shape: a receipt in a local or a message puts a real owner token into the log |
