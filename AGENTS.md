---
last_updated: "2026-12-24"
update_every: 10d
---

# LlamaIndex BrewPage

See [BrewPageToolSpec](llama_index/tools/brewpage/base.py) for tool registration and error dictionaries, the [client](llama_index/tools/brewpage/client.py) for transport and owner reuse. Keep [README examples](README.md) and [mocked tests](tests/test_tools.py) aligned with public methods.

When the package version in [pyproject.toml](pyproject.toml) changes, update the README install pin and client `USER_AGENT` together.

Run these local checks from the repository root. [CI](.github/workflows/ci.yml) also tests the installed wheel with `lowest-direct` and `highest` dependency resolution.
```sh
uv sync --locked --group test
uv run pytest -q
uv build
```

In `BrewPageToolSpec._call`, preserve `BrewPageError` and `OSError` messages. For `httpx.HTTPError` and `ValueError`, report only the exception type because the message can expose an owner token.

Leave `BREWPAGE_LIVE` unset. The optional live test creates a real publication. Pass its receipt directly to `_live_shape` and keep only the sanitized shape in test locals and assertion messages.

Never expose real owner tokens or management links in examples, commits or logs.

Do not tag or publish during setup maintenance.
