# llama-index-tools-brewpage

LlamaIndex tool spec that publishes HTML, Markdown, JSON, key-value stores and files to [BrewPage](https://brewpage.app) and returns a shareable URL. Free, no account, no API key.

<p>
<a href="https://pypi.org/project/llama-index-tools-brewpage/"><img height="18" alt="PyPI" src="https://img.shields.io/pypi/v/llama-index-tools-brewpage"></a>
<a href="https://github.com/kochetkov-ma/llama-index-tools-brewpage/blob/main/LICENSE"><img height="18" alt="License" src="https://img.shields.io/pypi/l/llama-index-tools-brewpage"></a>
<a href="https://github.com/kochetkov-ma/llama-index-tools-brewpage/actions/workflows/ci.yml"><img height="18" alt="CI" src="https://github.com/kochetkov-ma/llama-index-tools-brewpage/actions/workflows/ci.yml/badge.svg"></a>
</p>

## Install

```bash
pip install llama-index-tools-brewpage==0.2.1
```

Works with `llama-index-core` 0.13 and 0.14 on Python 3.10 and newer.

## Usage

```python
from llama_index.tools.brewpage import BrewPageToolSpec

spec = BrewPageToolSpec()
page = spec.publish_page("# Weekly report\n\nAll green.", format="markdown")
print(page["url"])              # page link, share it
print(page["management_link"])  # private: edits or deletes the page
```

With an agent (any function-calling LLM):

```python
from llama_index.core.agent.workflow import FunctionAgent
from llama_index.tools.brewpage import BrewPageToolSpec

agent = FunctionAgent(tools=BrewPageToolSpec().to_tool_list(), llm=llm)
response = await agent.run("Write a one-page HTML changelog and publish it.")
```

## Tools

| Tool | API | Result |
|---|---|---|
| `publish_page` | `POST /api/html` | HTML or Markdown page URL |
| `publish_json` | `POST /api/json` | JSON document URL |
| `create_kv_store` | `POST /api/kv` | Key-value store URL, one initial key |
| `upload_file` | `POST /api/files` | Download or page URL for a local file |

Every tool also takes `ttl_days`, `password` and `namespace` and returns a dict with `url`, `id`, `namespace`, `owner_token`, `management_link`, `expires_at`. API errors (rate limits, refused content), timeouts, connection failures and unreadable answers come back as `{"error": "..."}` so the agent can react.

`url` is the page link. `management_link` is the management link with its key (`https://brewpage.app/manage/...#k=...`): anyone who has it can edit or delete the publication. The tool descriptions tell the agent to give the user both, to keep `owner_token` for later updates and show it on request, and never to post the management link or the token publicly (public page, repo, shared channel). `management_link` is `None` when the API returned an existing publication without a new key.

The first call gets an owner token; the spec reuses it, so all publications share one owner. To keep it across runs, pass it in:

```python
from llama_index.tools.brewpage import BrewPageClient, BrewPageToolSpec

spec = BrewPageToolSpec(client=BrewPageClient(owner_token="..."))
```

Environment: `BREWPAGE_OWNER_TOKEN`, `BREWPAGE_NAMESPACE`, `BREWPAGE_BASE_URL` (default `https://brewpage.app`).

## Page data and your domain

The page tool and `BrewPageClient.publish_page` also accept `state` (a settings object; `{}` enables defaults) and `domain` (an owned hostname). These options apply to HTML pages. Omit `state` or pass `None` to leave Page data settings unchanged. The HTML uses the [visitor SDK](https://brewpage.app/llms-page-data.txt); the declaration stays in the publish request.

This example requests private visitor replies and a custom hostname in one publication. For the hostname, set `BREWPAGE_OWNER_TOKEN` to an owner token already linked to your BrewPage profile before creating the client. For Page data alone, omit `domain`; no account is needed.

```python
from llama_index.tools.brewpage import BrewPageClient, BrewPageToolSpec

html = """<!doctype html><meta charset="utf-8"><title>Event replies</title>
<form><label>Your reply <textarea name="reply" required></textarea></label><button>Send</button></form>
<p>What you enter is saved on BrewPage and can be read by this page's author.</p><p role="status"></p>
<script src="https://brewpage.app/js/state.js"></script>
<script>
document.querySelector("form").addEventListener("submit", async function (event) {
  event.preventDefault();
  const note = document.querySelector('[role="status"]');
  const store = await bp.state();
  if (!store) { note.textContent = "Saving is not available right now."; return; }
  try {
    await store.col("answers").add({text: this.elements.reply.value});
    note.textContent = "Saved.";
  } catch (error) { note.textContent = error.message; }
});
</script>"""

spec = BrewPageToolSpec(client=BrewPageClient())
page = spec.publish_page(
    html,
    state={"collections": {"answers": {}}},
    domain="www.example.com",
)
print(page["url"])
print(page.get("custom_domain", {}).get("nextStep", page.get("notices", [])))
```

When either option is supplied, the receipt includes the service's available `notices`, `custom_domain`, `delivery_mode`, `delivery_mode_reason` and `delivery_notice` fields. The returned `url` is the actual BrewPage address. A domain request can leave the publication live while returning a notice explaining why the hostname was not attached. For a pending domain, create the returned DNS records, follow `nextStep`, check once after the change, then read status until it is `active`. This adapter does not change DNS or poll automatically. Without either option, the existing six-field receipt is unchanged.

The private `management_link` opens the publication's Data tab for the author. Visitor entries stay attached to the publication; do not put an owner token or management link in the HTML. To reopen a publication in a new process, retain its private receipt and supply the same owner token to the new client.

## Limits

- Hosting is temporary: `ttl_days` sets how long a publication stays.
- Without `namespace` a publication is private: unlisted and not indexed, but anyone with the link can open it. Add `password` to restrict reads.
- `namespace="public"` lists pages in the public gallery and search engines. Never put secrets or personal data there.
- Size caps: HTML 5 MB, JSON 1 MB, KV value 1 MB, file 5 MB (video 20 MB). Current values: [brewpage.app/api/limits](https://brewpage.app/api/limits).

## Related

- [BrewPage](https://brewpage.app) and its [API](https://brewpage.app/api)
- [API reference](https://kochetkov-ma.github.io/brewpage-openapi/)
- [langchain-brewpage](https://github.com/kochetkov-ma/langchain-brewpage): the same tools for LangChain ([PyPI](https://pypi.org/project/langchain-brewpage/))
- [brewpage-publish-plugins](https://github.com/kochetkov-ma/brewpage-publish-plugins): other integrations
- [brewpage-mcp](https://www.npmjs.com/package/brewpage-mcp): MCP server on npm; source and OpenAPI contract in [brewpage-openapi](https://github.com/kochetkov-ma/brewpage-openapi)
- [brewpage-action](https://github.com/kochetkov-ma/brewpage-action): GitHub Action that publishes CI artifacts ([Marketplace](https://github.com/marketplace/actions/publish-to-brewpage))
- [brewpage-cookbook](https://github.com/kochetkov-ma/brewpage-cookbook): interactive recipes published on BrewPage
- [brewpage-templates](https://github.com/kochetkov-ma/brewpage-templates): code of the 27 official templates, one HTML file each, such as games, forms, polls and planners that save what visitors enter
- [brewpage-obsidian](https://github.com/kochetkov-ma/brewpage-obsidian): Obsidian plugin that publishes notes ([Obsidian community](https://community.obsidian.md/plugins/brewpage-publisher))
- [brewpage-browser-extension](https://github.com/kochetkov-ma/brewpage-browser-extension): browser extension that publishes pages, selections and files
- [brewpage-codex-plugin](https://github.com/kochetkov-ma/brewpage-codex-plugin): Codex plugin with the publishing skill and remote MCP

## Development

```bash
uv sync --group test
uv run pytest
BREWPAGE_LIVE=1 uv run pytest -m live   # publishes one private page on production
```

## Support

info@brewpage.app or [GitHub issues](https://github.com/kochetkov-ma/llama-index-tools-brewpage/issues).

## License

[MIT](https://github.com/kochetkov-ma/llama-index-tools-brewpage/blob/main/LICENSE)

---

Also by the author: [Yasna](https://yasna.bot) — a personal AI assistant for work and family: reminders, shopping, budget and plans in one chat.
