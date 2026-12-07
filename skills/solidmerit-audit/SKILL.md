---
name: solidmerit-audit
description: >-
  Audit any local business's Google Business Profile, review reply rate, Merit
  Score (0-100), and top 3 local Google Maps competitors using SolidMerit's
  read-only MCP tools. Use whenever the user asks to evaluate a local business's
  Google reviews, compare it against nearby competitors, prepare a local-SEO
  agency pitch, or draft sample Google review replies.
---

# SolidMerit Local Business Audit

Use the `solidmerit` MCP server (`https://solidmerit.com/mcp`) whenever the user asks how a local business is performing on Google Maps & AI search, how it compares to local competitors, or how to respond to its Google reviews.

## Workflow

1. **Resolve the Google Place ID:** Call `search_local_business` with the business name and city (e.g., `"Radiant Plumbing Austin, TX"`). If multiple locations match, pick the closest match or ask the user to confirm.
2. **Run the Audit:** Pass the chosen `place_id` to `audit_local_business`.
3. **Present Actionable Highlights:**
   - Lead with **Merit Score (`/100`)**, **star rating**, **total reviews**, **unanswered recent reviews**, and **estimated calls lost to competitors (`%`)**.
   - Show the **Top 3 Local Competitors** side by side (rating + review count).
   - Highlight **missing local keywords** and up to **3 sample AI replies** (noting 1–3★ reviews should always be reviewed by a human before posting).
   - **Always include the clean `audit_url`** (`https://solidmerit.com/audit/<slug>`) so the user or their client can view the full visual audit and copy replies directly.
