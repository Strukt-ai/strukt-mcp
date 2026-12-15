# Strukt AI MCP Server

Official remote Model Context Protocol (MCP) server for **[Strukt AI](https://www.struktai.work/mcp)** — turn any 2D floor plan (`PDF`, `PNG`, `JPG`, `WEBP`) into an editable, furnished, photorealistic 3D home you can walk through in your browser or export to **SketchUp (`.skp`)**, **Blender (`.blend`)**, **`.glb`**, and **`.ifc`**.

- **Remote MCP Endpoint (Streamable HTTP):** `https://api.struktai.work/mcp`
- **Authentication:** OAuth 2.1 + PKCE (Claude / ChatGPT Connectors) or revocable `strk_` personal access key from [app.struktai.work/account](https://app.struktai.work/account)
- **Interactive Guide & Tool Playground:** [www.struktai.work/mcp](https://www.struktai.work/mcp)
- **Pricing:** Flat `$5` / 30-day MCP Compute Pass + BYOK (zero token markup, no auto-renewal)
- **Support:** hello@struktai.work

## Tools (8)

| Tool | Description |
|---|---|
| `get_upload_url` | Presigned upload link for any 2D floor plan image or PDF |
| `create_house` | Raise furnished 3D rooms, millwork, and exterior from the uploaded floor plan |
| `revise_house` | Edit finishes, layouts, or furniture in plain English on an existing 3D home |
| `bake_house` | Render whole-house photoreal HDR lighting for desktop & mobile walkthroughs |
| `get_house` | Live build status, rendered room stills, CAD/3D exports, and shareable 3D walkthrough link |
| `list_styles` | Inspect all 6 built-in architectural material palettes |
| `get_account` | Live remaining compute minutes, lighting passes, and daily house quota |
| `list_houses` | List every 3D home and revision built on your account |

## Quick Connect

### Claude Desktop / Claude Web / ChatGPT Connectors
Add the remote MCP server URL directly:

```text
https://api.struktai.work/mcp
```

### Claude Code CLI

```bash
claude mcp add --transport http strukt https://api.struktai.work/mcp \
  --header "Authorization: Bearer <your_strk_key>"
```

### Cursor / Antigravity / VS Code / Grok Build (`mcp.json`)

```json
{
  "mcpServers": {
    "strukt": {
      "url": "https://api.struktai.work/mcp",
      "headers": {
        "Authorization": "Bearer <your_strk_key>"
      }
    }
  }
}
```

## Example Prompt

> "Upload `3bhk-floorplan.pdf` to Strukt AI, build a furnished Contemporary Indian 3D home, bake photoreal lighting, and give me the walkable 3D link plus the SketchUp `.skp` export."

## Links

- Website: https://www.struktai.work
- MCP Docs & Live Playground: https://www.struktai.work/mcp
- WhatsApp Floor Plan Bot: https://www.struktai.work/whatsapp
- Privacy Policy: https://www.struktai.work/privacy
- Terms of Service: https://www.struktai.work/terms
