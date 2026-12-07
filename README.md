# SolidMerit MCP Server

Audit any local business's Google Business Profile, review reply rate, **Merit Score (0–100)**, and **top 3 local Google Maps competitors** in one read-only call — free, with no login or API key required.

- **Remote MCP Endpoint (Stateless Streamable HTTP):** `https://solidmerit.com/mcp`
- **Official MCP Registry:** `com.solidmerit/audit`
- **Setup Guide:** https://solidmerit.com/for-agents
- **Machine-Readable Overview:** https://solidmerit.com/llms.txt

---

## Quick Setup

### Claude (Web & Desktop)
1. Open **Settings → Connectors** and click **Add custom connector**.
2. Name it **SolidMerit** and enter `https://solidmerit.com/mcp`.
3. Leave authentication empty and save.

### ChatGPT
1. Open **Settings → Apps & Connectors** (enable Developer Mode if prompted).
2. Click **Create**, name it **SolidMerit**, and enter `https://solidmerit.com/mcp`.
3. Select **No authentication** and save.

### Cursor / Antigravity / Streamable HTTP MCP Clients
Add to `.cursor/mcp.json` or `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "solidmerit": {
      "url": "https://solidmerit.com/mcp"
    }
  }
}
```

---

## Available Tools

Both tools are annotated `readOnlyHint: true`, `destructiveHint: false`, `openWorldHint: true`.

| Tool | Input | What It Returns |
| :--- | :--- | :--- |
| `search_local_business` | `{ "query": "Business Name City" }` | Up to 5 Google Maps candidates with `place_id`, `name`, and `address`. |
| `audit_local_business` | `{ "place_id": "ChIJ..." }` | Star rating, total review count, unanswered recent review count, 0–100 Merit Score breakdown, estimated calls lost to competitors (`%`), top 3 local competitors, missing local keywords, up to 3 sample AI replies, and a clean shareable `audit_url`. |

---

## Example Prompts

- *"Audit Radiant Plumbing in Austin, TX and compare their Google rating and reply rate against their top 3 local competitors. Include the shareable audit link."*
- *"Check the Google Business Profile Merit Score for Bright Smile Dental in Denver, CO and list the top 3 review gaps to discuss on our intro call."*
- *"Run a SolidMerit audit on Apex Plumbing & Sewer in Chicago, IL and show 3 sample owner replies for their unanswered Google reviews."*

---

## Included in This Repository

- `server.json` — Official MCP Registry manifest (`com.solidmerit/audit`)
- `plugin.json` & `mcp_config.json` — Antigravity plugin bundle configuration
- `skills/solidmerit-audit/SKILL.md` — Companion agent skill for local business audit workflows
- `assets/logo.svg` — SolidMerit emblem

---

## Links & Legal

- Website: https://solidmerit.com
- Privacy Policy: https://solidmerit.com/privacy
- Terms of Service: https://solidmerit.com/terms
- Support: support@solidmerit.com

SolidMerit is a product of **Accelerating Progress Inc.**
