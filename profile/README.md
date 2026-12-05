<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.svg">
  <img src="./assets/wordmark.svg" alt="OAIRoute" width="340">
</picture>

### One OpenAI-compatible endpoint for every frontier model.

Claude, GPT, Gemini, Grok, DeepSeek, Qwen, Kimi, GLM and MiniMax —<br>
one key, one schema, one bill.

<br>

<a href="https://oairoute.com"><img alt="Website" src="https://img.shields.io/badge/website-oairoute.com-2563eb?style=flat-square"></a>
<a href="https://docs.oairoute.com"><img alt="Docs" src="https://img.shields.io/badge/docs-docs.oairoute.com-0ea5e9?style=flat-square"></a>
<a href="https://api.oairoute.com"><img alt="Console" src="https://img.shields.io/badge/console-api.oairoute.com-6366f1?style=flat-square"></a>
<img alt="OpenAI compatible" src="https://img.shields.io/badge/API-OpenAI--compatible-111827?style=flat-square">

</div>

---

OAIRoute is an OpenAI-compatible API gateway for teams that use more than one model lab. Point your existing client at `https://api.oairoute.com/v1`, change the model string, and the gateway handles protocol translation, channel selection, failover and billing.

No SDK to install. No request format to learn.

## Why developers route through OAIRoute

| | |
|---|---|
| **One protocol, every model** | Anthropic Messages, Gemini native and provider-native formats are translated to the OpenAI schema on the fly. Switching labs is a string change. |
| **Automatic failover** | Multiple upstream channels per model. When one degrades, requests reroute instead of returning a 529 to your users. |
| **Keys, budgets, usage** | Per-key spend limits, request logs and token accounting. Issue scoped keys per environment and revoke one without rotating the rest. |
| **Streaming stays intact** | SSE streaming, tool calling, vision inputs and prompt caching pass through untouched. |
| **Every modality** | Text, reasoning, vision, image, video, music and speech. One api key covers the catalog; Seedance and Seedream use a separate ark key. |
| **Honest pricing** | Pay-as-you-go. Every model is listed at its lowest available channel, not a single fixed rate. |

## Quick start

```bash
curl https://api.oairoute.com/v1/chat/completions \
  -H "Authorization: Bearer $OAIROUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-5",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_OAIROUTE_KEY",
    base_url="https://api.oairoute.com/v1",   # only this changes
)

resp = client.chat.completions.create(
    model="claude-opus-5",
    messages=[{"role": "user", "content": "Hello"}],
)
print(resp.choices[0].message.content)
```

[Create a key](https://api.oairoute.com/keys) · [Full quick start](https://docs.oairoute.com/guide/quickstart) · [API reference](https://docs.oairoute.com/api/)

## Model coverage

| Lab | What you can call |
|---|---|
| Anthropic | Claude Fable, Opus, Sonnet, Haiku |
| OpenAI | GPT-6, GPT-5.x, o-series, GPT Image |
| Google | Gemini Pro / Flash / Live, Imagen, Veo, Nano Banana |
| xAI | Grok |
| DeepSeek | DeepSeek V4 |
| Alibaba | Qwen |
| Moonshot | Kimi |
| Zhipu | GLM |
| MiniMax | MiniMax M |
| ByteDance | Seedance, Seedream |
| Midjourney | Midjourney |
| Suno | Suno music |

**200+ model IDs are live.** The catalog moves weekly — the current list is always at [oairoute.com/#models](https://oairoute.com/#models), or as JSON at `GET https://api.oairoute.com/api/pricing`.

> **Two domains.** Text, reasoning, vision, audio and most image/video models use `api.oairoute.com`. Seedance and Seedream use `ark.oairoute.com` with a separate key and balance. Keys are not interchangeable.

## Repositories

| Repository | What it is |
|---|---|
| [oairoute](https://github.com/OAI-Route/oairoute) | Product overview, machine-readable model catalog, changelog |
| [oairoute-examples](https://github.com/OAI-Route/oairoute-examples) | Copy-paste examples: cURL, Python, Node.js, streaming, tools, vision, image, video |
| [oairoute-mcp](https://github.com/OAI-Route/oairoute-mcp) | MCP server for the docs — Claude Code, Codex, Cursor, VS Code and OpenCode |

## Start with the right integration

- [Claude Code](https://docs.oairoute.com/integrations/claude-code)
- [Codex CLI](https://docs.oairoute.com/integrations/codex-cli)
- [Cursor](https://docs.oairoute.com/integrations/cursor)
- [Cline](https://docs.oairoute.com/integrations/cline)
- [Cherry Studio](https://docs.oairoute.com/integrations/cherry-studio)
- [OpenCode](https://docs.oairoute.com/integrations/opencode)
- [LangChain](https://docs.oairoute.com/integrations/langchain)
- [All integrations](https://docs.oairoute.com/integrations/)

## Support

- **Email:** support@oairoute.com
- **Telegram:** [@oairoute](https://t.me/oairoute)
- **Bugs and feature requests:** open an issue in the relevant repository
- **Security:** see [SECURITY.md](https://github.com/OAI-Route/.github/blob/main/SECURITY.md)

---

<sub>OAIRoute is an independent API gateway. It is not affiliated with OpenAI, Anthropic, Google, xAI, DeepSeek, Alibaba, Moonshot, Zhipu, MiniMax, ByteDance, Midjourney or Suno. All trademarks belong to their respective owners. Requests are proxied to official provider endpoints.</sub>
