# LlamaIndex BrewPage

For tool registration and error dictionaries, see [BrewPageToolSpec](llama_index/tools/brewpage/base.py). For transport and owner reuse, see the [client](llama_index/tools/brewpage/client.py). Keep the [README examples](README.md) and [mocked tests](tests/test_tools.py) aligned with the public methods.

Run the locked local checks and build from the repository root. Then follow [CI](.github/workflows/ci.yml) to test the wheel with both `lowest-direct` and `highest` dependency resolution.
```sh
uv sync --locked --group test
uv run pytest -q
uv build
```

Leave `BREWPAGE_LIVE` unset: the optional live test creates a real publication. Never expose real owner tokens or management links in examples, commits or logs. Do not tag or publish during setup maintenance.
