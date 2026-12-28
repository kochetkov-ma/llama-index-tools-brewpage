---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Reference patterns

## Tools for the agent

| Work | Copy from | Keep / trap |
|---|---|---|
| New tool | `llama_index/tools/brewpage/base.py::BrewPageToolSpec.create_kv_store` | add its name at the END of `spec_functions`: `tests/test_tools.py` picks tools by position; the docstring is sent to the model as the description, so keep it one plain sentence |
| Tool list | `llama_index/tools/brewpage/base.py::BrewPageToolSpec.to_tool_list` | the override stays: without an explicit description llama-index-core puts the whole signature into it, and the `_HANDOFF` text is lost |
| Shared parameters | `llama_index/tools/brewpage/base.py::Namespace` | reuse `Ttl`, `Password`, `Namespace`; their text reaches the model, so a local copy drifts |
| Tool that parses its input | `llama_index/tools/brewpage/base.py::BrewPageToolSpec.publish_json` | catch the `ValueError` in the tool and return `{"error": ...}` with its text; `_call` never sees it |
| Failure of a client call | `llama_index/tools/brewpage/base.py::BrewPageToolSpec._call` | `BrewPageError` and `OSError` keep their text; `httpx.HTTPError` and `ValueError` give only the type name, because their text can quote the owner token; `BrewPageClient` itself still raises them |

## HTTP client

| Work | Copy from | Keep / trap |
|---|---|---|
| New endpoint | `llama_index/tools/brewpage/client.py::BrewPageClient._post` | never call `_post_request` directly: `_post` lets one call without an owner token run at a time, else parallel first calls get different owners; calls with a token stay parallel |
| Optional page setting | `llama_index/tools/brewpage/client.py::BrewPageClient.publish_page` | test `is not None`, not truth: `state={}` means "enable defaults"; `state` goes into the body, `domain` into the query |
| New response field | `llama_index/tools/brewpage/client.py::BrewPageClient._post_request` | add it to the `include_page_details` pairs; without `state` or `domain` the result keeps exactly six keys, as README promises |

## Do not copy

| Seen in | Why | Instead |
|---|---|---|
| `llama_index/tools/brewpage/client.py::annotations` | the `__future__` import turns annotations into strings; llama-index-core passes them on unresolved, so in the tool module it breaks the tool schemas (pydantic: `not fully defined`) | keep `llama_index/tools/brewpage/base.py` without that import |
