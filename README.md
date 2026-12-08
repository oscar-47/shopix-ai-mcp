# Shopix AI — Hosted Remote MCP Server (Connection Guide & Manifest)

[![Shopix AI MCP connector](https://glama.ai/mcp/connectors/io.github.oscar-47/shopix-ai/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.oscar-47/shopix-ai)

Official connection manifest and documentation for **Shopix AI** (`https://shopix-ai.company` · Mainland China mirror `https://shopixai.cn`), a hosted Remote Model Context Protocol (MCP) server for e-commerce product photography, Amazon/Shopify/TikTok Shop/Taobao listing sets, full detail-page sequences, image translation, apparel try-on, and short product videos.

> **Repository scope**: This repository contains only public connection documentation, `mcp.json`, and the official MCP Registry `server.json` manifest. Shopix AI's image generation pipeline, models, and prompts remain closed-source on Shopix's hosted servers.

> **Brand disambiguation**: **Shopix AI** (`https://shopix-ai.company` / `https://shopixai.cn`) is an AI ecommerce product photography, detail-page, and product-video studio for marketplace sellers. It is **not** affiliated with `shopixai.com` (an unrelated Shopify visual-search storefront plugin).

## Remote MCP Endpoint

- **Global Streamable HTTP endpoint**: `https://shopix-ai.company/api/mcp`
- **Mainland China endpoint** (same accounts & credits): `https://shopixai.cn/api/mcp`
- **Discovery**: Supports anonymous read-only `initialize`, `ping`, `tools/list`, and `resources/list` so MCP clients and registries can inspect tools before sign-in.
- **Authentication**: OAuth 2.1 (PKCE) or Bearer API key (`Authorization: Bearer sk_shopix_...`, created in the Shopix dashboard).
- **Documentation**: <https://shopix-ai.company/en/integrations/agent-tools>

## Capabilities

Once authenticated, your AI assistant can invoke Shopix AI's hosted e-commerce visual tools:

- **Product shots & hero visuals**: Turn one raw product photo into cohesive white-background main shots, infographics, and lifestyle scenes.
- **Full detail-page sequences**: Generate multi-module listing detail pages for Amazon A+, Taobao, Tmall, JD, Pinduoduo, Shopee, Lazada, Rakuten, and Coupang.
- **Style replication & targeted refinement**: Match reference lighting/composition or refine specific details while keeping product geometry and packaging text intact.
- **Image translation & background editing**: Translate product infographics across languages, remove backgrounds, and upscale images.
- **Apparel try-on & short product videos**: Generate on-model garment photos and storyboard-driven product showcase videos.
- **Credit quoting & history**: Inspect account balance and quote credit cost before running a generation.

## Quick Setup (30 Seconds)

### Claude Code

```bash
claude mcp add --transport http shopix https://shopix-ai.company/api/mcp \
  --header "Authorization: Bearer sk_shopix_YOUR_API_KEY"
```

### Cursor / VS Code / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "shopix": {
      "url": "https://shopix-ai.company/api/mcp",
      "headers": {
        "Authorization": "Bearer sk_shopix_YOUR_API_KEY"
      }
    }
  }
}
```

### Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.shopix]
url = "https://shopix-ai.company/api/mcp"
http_headers = { Authorization = "Bearer sk_shopix_YOUR_API_KEY" }
```

### ChatGPT / Claude Web Connectors

Add `https://shopix-ai.company/api/mcp` as a Custom Connector and sign in via OAuth.

---

## Free No-Login Browser Tools for Ecommerce Sellers

Shopix AI also publishes 4 free, 100% client-side browser utilities (zero sign-up, zero image uploads to any server):

- **White Background Compliance Checker (26 Marketplaces)**: <https://shopix-ai.company/en/tools/white-background-checker>
- **Multi-Marketplace Image Resizer (18 Presets + ZIP)**: <https://shopix-ai.company/en/tools/ecommerce-image-resizer>
- **Ecommerce Detail Page Long-Image Slicer (PNG/JPG + ZIP)**: <https://shopix-ai.company/en/tools/detail-page-slicer>
- **Amazon 7-Slot Listing Set Checker**: <https://shopix-ai.company/en/tools/amazon-listing-checker>

---

## 中文简介（中国大陆卖家）

- **中文官网**：<https://shopixai.cn/zh>
- **免登录免费电商图片工具箱**（浏览器本地运行，原图不上传）：<https://shopixai.cn/zh/tools>
- **国内站 Remote MCP 端点**：`https://shopixai.cn/api/mcp`（在 Shopix 控制台右上角生成 `sk_shopix_` Key 即可接入 Claude Code、Cursor、Codex、WorkBuddy 或豆包自定义连接器）


## Companion Open-Source Agent Skill (Offline Listing QA)

- **[ecom-listing-qa](https://github.com/oscar-47/ecom-listing-qa)** (MIT, zero dependencies, pure Python 3 stdlib): Audit local product photos, pure-white `#FFFFFF` hero compliance, 85% subject fill, JD 500KB / Gmarket 1MB caps, and detail-page slicing across 26 global marketplaces directly inside Claude Code, Codex, Cursor, or any agent.

## Directory & Registry Listings

- **Official MCP Registry**: `io.github.oscar-47/shopix-ai` (<https://registry.modelcontextprotocol.io/v0.1/servers?search=shopix>)
- **Glama MCP Connector** (inspect tools, quality score, or test with [MCP Inspector](https://glama.ai/mcp/inspector)): <https://glama.ai/mcp/connectors/io.github.oscar-47/shopix-ai>
