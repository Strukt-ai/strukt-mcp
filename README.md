# Strukt AI MCP Server

[![Strukt-ai/strukt-mcp MCP server](https://glama.ai/mcp/servers/Strukt-ai/strukt-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Strukt-ai/strukt-mcp)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-0066b8?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=Strukt%20AI&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.struktai.work%2Fmcp%22%7D)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-black)](https://cursor.com/install-mcp?name=Strukt%20AI&config=eyJ1cmwiOiJodHRwczovL2FwaS5zdHJ1a3RhaS53b3JrL21jcCJ9)

Give your AI a 2D floor plan — or describe a home in plain English. Your AI designs the layout and furniture, [Strukt AI](https://www.struktai.work/mcp) builds and renders it in headless Blender, and you get photoreal Cycles previews right in chat plus an interactive 3D walkthrough in your browser.

![A furnished two-bedroom home seen from above with its roof removed](assets/mcp-own-ai-house.webp)

*Designed by Claude through this connection in 18 minutes, from a written description.*

- **Endpoint (Streamable HTTP):** `https://api.struktai.work/mcp`
- **Sign-in:** One-click OAuth 2.1 in your browser (Google sign-in)
- **AI key:** Not needed — your own AI (Claude, ChatGPT, Cursor, Antigravity) designs the house
- **Free starter preview:** Connect and render Cycles previews of your first house free (no card, no API key), saved automatically as a Preview Draft on your [Strukt Dashboard](https://app.struktai.work).
- **3D Studio Pass:** $5 one-time for 30 days (no auto-renewal) unlocks interactive 3D walkthroughs, up to 8 whole-house Photoreal Lighting Bakes (60 GPU min), 480 cloud build minutes, and editable `.skp` / `.glb` / `.blend` exports.

## Connect

[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-0066b8?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=Strukt%20AI&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.struktai.work%2Fmcp%22%7D)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-black)](https://cursor.com/install-mcp?name=Strukt%20AI&config=eyJ1cmwiOiJodHRwczovL2FwaS5zdHJ1a3RhaS53b3JrL21jcCJ9)

*One-click buttons: opens your editor → click **Install** → sign in with Google when prompted.*

**Claude Directory:** Search **Strukt AI** in `claude.ai/directory` and click **Add**, then sign in.

**Google Antigravity:** Install as a native plugin (MCP server + `/design-3d-house` skill), then sign in with Google:

```bash
agy plugin install https://github.com/Strukt-ai/strukt-mcp
```

**Claude Code:** Run this, then type `/mcp`, choose `strukt`, and sign in:

```bash
claude mcp add --transport http strukt https://api.struktai.work/mcp
```

**Other MCP clients (`mcp.json`):**

```json
{
  "mcpServers": {
    "strukt": {
      "url": "https://api.struktai.work/mcp"
    }
  }
}
```

If your app can't open a browser for OAuth (e.g. remote SSH/WSL), create a Bearer access key on your [account page](https://app.struktai.work/account#mcp) and send it as `Authorization: Bearer <key>`.

## Try It

> Here is my 2D floor plan. Build it as a furnished 3D home with a warm minimalist interior and show me Cycles preview renders first.

> Design a sunlit two-bedroom courtyard villa with an open oak kitchen and covered terrace, then give me the interactive 3D walkthrough link.

> Load my pinned 3D editor notes on the latest home, apply the material changes, and bake photoreal studio lighting.

## Tools

| Tool | What it does |
|---|---|
| `start_house_session` | Opens a workspace from a floor plan (`upload_id`), a text brief, or an existing finished `house_id` (including pinned 3D editor notes) |
| `get_design_guide` | Architectural sizing rules, coordinates, and room layout conventions |
| `search_assets` | Searches the curated furniture and fixture catalog with metric dimensions |
| `apply_commands` | Adds or updates walls, rooms, openings, millwork, lighting, and furniture |
| `write_file`, `edit_file`, `read_file`, `list_files`, `run_script` | Headless Blender Python workshop for custom geometry and finishes |
| `build_preview`, `get_run`, `cancel_run` | Renders Cycles preview images in chat, tracks progress, or cancels a run |
| `finish_house` | Publishes the walkable 3D house (`.glb`, `.blend`, `.skp`) and editor/share links |
| `bake_house` | Runs whole-house raytraced Photoreal Lighting Bake for desktop and mobile 3D viewing |
| `show_house` | Renders an interactive house card right inside chat (MCP Apps `ui://strukt/house`) |
| `get_upload_url`, `import_skp` | Uploads a 2D floor plan image or imports an existing SketchUp `.skp` model |
| `get_account`, `list_houses`, `get_house`, `delete_house` | Checks remaining build/bake minutes, lists houses, fetches links, or deletes a house |

## Links

[Setup guide](https://www.struktai.work/mcp) · [Explore Live 3D Homes](https://www.struktai.work/explore) · [Compare vs Planner 5D & V-Ray](https://www.struktai.work/compare) · [Account & 3D Studio Pass](https://app.struktai.work/account#mcp) · [Glama Connector](https://glama.ai/mcp/connectors/work.struktai/strukt-mcp) · [Privacy](https://www.struktai.work/privacy) · [Terms](https://www.struktai.work/terms) · founder@struktai.work
