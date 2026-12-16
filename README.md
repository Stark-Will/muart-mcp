# Muart API — Remote MCP Server (`https://muart.ai/mcp`)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-stark-will-muart-mcp-360afd47/badge.svg)](https://www.tensorblock.co/mcp/servers/github-stark-will-muart-mcp-360afd47)

Stateless, first-party **Streamable HTTP** Model Context Protocol (MCP) server for multimodal AI media generation (**image, video, and audio**) powered by **[Muart API](https://muart.ai/)**.

Zero local `npx`, Python, or Docker wrappers required — connect Claude Code, Cursor, Codex, Windsurf, or any MCP-compatible client directly to `https://muart.ai/mcp`.

## Remote Endpoint Details

| Property | Value |
| :--- | :--- |
| **Endpoint URL** | `https://muart.ai/mcp` |
| **Transport** | Stateless Streamable HTTP (`2025-03-26` / `2024-11-05`) |
| **Authentication** | `Authorization: Bearer <MUART_API_KEY>` (mint scoped keys at [muart.ai/keys](https://muart.ai/keys)) |
| **Documentation** | [https://muart.ai/guides/mcp-ai-media-server](https://muart.ai/guides/mcp-ai-media-server) |
| **API Docs & Catalog** | [https://muart.ai/docs](https://muart.ai/docs) · [https://muart.ai/models](https://muart.ai/models) |

## Exposed MCP Tools (5 Typed Tools)

1. **`models_list`** — List available image, video, and audio models with supported modes, aspect ratios, resolutions, and durations (`$0`, read-only).
2. **`prices_get`** — Inspect live upfront millicredit pricing and `price_version` before calling a model (`$0`, read-only).
3. **`credits_get`** — Verify remaining wallet balance and credit status (`$0`, read-only).
4. **`generation_create`** — Submit idempotent image, video, or audio generation tasks with upfront pricing and automatic `$0.00` refund on failed tasks.
5. **`task_get`** — Poll task status until completion and inspect resulting asset IDs and MIME types.

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http muart-api https://muart.ai/mcp \
  --header "Authorization: Bearer $MUART_API_KEY"
```

### Cursor / Windsurf / Standard `mcpServers` JSON
```json
{
  "mcpServers": {
    "muart-api": {
      "type": "http",
      "url": "https://muart.ai/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MUART_API_KEY"
      }
    }
  }
}
```

## Pricing & Safeguards
- Pay-as-you-go one-time credit packs that never expire
- Automatic `$0.00` refund on failed generations
- Scoped API keys with per-key credit spending caps

## Links
- Website: https://muart.ai/
- Remote MCP Guide: https://muart.ai/guides/mcp-ai-media-server
- Agent Skill (`SKILL.md`): https://muart.ai/SKILL.md
- API Reference: https://muart.ai/docs
