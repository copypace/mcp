<p align="center">
  <img src="./assets/logo-512.png" alt="CopyPace Logo" width="84" height="84" />
</p>

<h1 align="center">CopyPace MCP Server</h1>

<p align="center">
  <strong>Cloud clipboard, AI post cards with Mobile Share QR, live HTML website hosting &amp; UI component snips for Claude, ChatGPT, Cursor, VS Code, Windsurf, and Muse AI.</strong>
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=copypace">Official MCP Registry: <code>com.copypace/copypace</code></a> ·
  <a href="https://copypace.com/docs/mcp-server">Full Docs</a> ·
  <a href="https://copypace.com/try">Try Live Sandbox (No Signup)</a> ·
  <a href="https://copypace.com">copypace.com</a>
</p>

---

## Remote Endpoint

| Field | Value |
| --- | --- |
| **Server Name** | `com.copypace/copypace` |
| **MCP Endpoint** | `https://copypace.com/api/mcp` |
| **Transport** | Streamable HTTP (`streamable-http`) |
| **Authentication** | OAuth 2.1 + PKCE (`S256`) with Dynamic Client Registration, or Bearer API Key |
| **OAuth Metadata** | `https://copypace.com/.well-known/oauth-authorization-server` |
| **Scopes** | `clips:read`, `clips:write`, `boards:read`, `boards:write` |

---

## What You Can Do With CopyPace MCP

- **Synced Cloud Clipboard for AI:** Read your latest copied text, code, tables (CSV), screenshots, and UI component snips directly inside any AI chat — and save cleaned outputs back to your Chrome, Firefox, macOS, Windows, Linux, or CLI clipboard.
- **Instant Live HTML Websites & Editable Client Menus:** Generate full responsive HTML/CSS pages, menus, or slide decks and publish clean fullscreen links (`https://copypace.com/w/<token>`) with real `1200×630` OpenGraph previews, 1-click website color palettes, and optional secret client inline-editing links.
- **AI Social Post Cards & Carousels with QR Handoff:** Render crisp `1:1`, `4:5`, `9:16`, or `16:9` HTML/CSS post cards and multi-slide carousels with 1-click color palette restyling and scannable Mobile Share QR codes (`https://copypace.com/m/<token>`).
- **Direct Image Hosting for AI Websites:** Upload PNG/JPEG/WebP images via `save_clip` + `share_clip` to get hotlinkable, immutably cached `https://copypace.com/api/share/<token>/image` URLs (with `?w=` / `?q=` resizing).
- **Zero-Knowledge Vault Protection:** Encrypted secrets are strictly blocked from MCP reads and public sharing.

---

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http copypace https://copypace.com/api/mcp
```

### Claude.ai / Claude Desktop / ChatGPT / Muse AI (Custom Remote Connector)
1. Open **Settings → Connectors / MCP Servers → Add Custom Connector**.
2. Enter the Remote MCP URL:
   ```text
   https://copypace.com/api/mcp
   ```
3. Choose **OAuth** (auto-discovered via Dynamic Client Registration) and sign in to your CopyPace account.

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "copypace": {
      "url": "https://copypace.com/api/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)
```json
{
  "servers": {
    "copypace": {
      "type": "http",
      "url": "https://copypace.com/api/mcp"
    }
  }
}
```

### API Key Authentication (Alternative to OAuth)
Generate a scoped API key in [CopyPace Dashboard → Settings → API Keys](https://copypace.com/dashboard) and send:
```http
Authorization: Bearer <YOUR_COPYPACE_API_KEY>
```

---

## Available Tools (18)

### Clipboard & Boards
| Tool | Description | Access |
| --- | --- | --- |
| `get_account_status` | Return plan tier, clip/board counts, and limits | Read |
| `get_latest_clip` | Fetch the most recently copied clip (optional type/board filter) | Read |
| `list_clips` | List recent clips with type, board, and pinned filters | Read |
| `search_clips` | Full-text search across clips, tags, domains, and `/shortcuts` | Read |
| `get_clip` | Fetch full clip details, image preview, CSV table, or HTML/React/Tailwind UI snip | Read |
| `get_latest_ui_snip` | Fetch latest captured UI Component Snip formatted as HTML, CSS, React JSX, or Tailwind | Read |
| `save_clip` | Save text, code, URL, table, image (with hotlinkable `image_url`), or HTML website/menu with optional `palettes` and share links | Write |
| `share_clip` | Create or revoke public share links (`/s/...`, `/w/...`, `/api/share/<token>/image`, secret edit links) | Write |
| `update_clip` | Update clip content, tags, note, `/shortcut`, board, pin state, or slide deck | Write |
| `delete_clip` | Move a clip to 30-day Trash (soft delete) | Write |
| `list_boards` | List CopyPace collections / boards and clip counts | Read |

### Social Post Cards, QR Handoff & Publishing
| Tool | Description | Access |
| --- | --- | --- |
| `create_mobile_share_qr` | Render a 1–10 slide HTML/CSS post card or carousel to PNGs with AI color palettes, aspect ratios, and a scannable Mobile Share QR (`copypace.com/m/...`) | Write |
| `restyle_social_post` | Re-render a saved post card/carousel to a new aspect ratio (`1:1`, `4:5`, `9:16`, `16:9`) or color palette in 1 click | Write |
| `list_social_accounts` | List connected Facebook, Instagram, and Threads accounts plus recent publish history | Read |
| `create_social_draft` | Create a 1-step Mobile Share draft link for external/generated images + caption | Write |
| `publish_social_post` | Publish or schedule post cards/carousels to connected Facebook, Instagram, or Threads accounts | Write |
| `edit_social_post` | Edit the caption of a published social post | Write |
| `delete_social_post` | Delete a published social post or cancel a scheduled post | Write |

### Built-In Prompts (4)
- `ui_snip_to_react` — Convert your latest captured UI Snip into clean React + Tailwind
- `analyze_latest_table` — Analyze your latest copied HTML table / CSV
- `polish_and_save_clip` — Proofread/refactor your latest clip and save it back
- `create_editable_menu_or_page` — Generate a live editable client menu or landing page with read-only + manager edit links

---

## Example Prompts
- *"Grab my latest UI snip from CopyPace and convert it into a reusable React + Tailwind component."*
- *"Design a 4:5 product launch post card with 4 color palettes and give me a CopyPace QR code so I can post it from my phone."*
- *"Build a mobile-ready landing page for a neighborhood bakery with 4 custom brand color palettes, save it to CopyPace, and give me the live fullscreen link."*
- *"Search my CopyPace clips for `postgres` and summarize my saved connection snippets."*

---

## Links & Support
- **Website:** https://copypace.com
- **Try Live HTML Sandbox (No Signup):** https://copypace.com/try
- **MCP Documentation:** https://copypace.com/docs/mcp-server
- **Privacy Policy:** https://copypace.com/privacy
- **Terms of Service:** https://copypace.com/terms
- **Security:** [SECURITY.md](./SECURITY.md)
