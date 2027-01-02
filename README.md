# Strukt AI MCP Server

[![Strukt-ai/strukt-mcp MCP server](https://glama.ai/mcp/servers/Strukt-ai/strukt-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Strukt-ai/strukt-mcp)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-0066b8?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=Strukt%20AI&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.struktai.work%2Fmcp%22%7D)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-black)](https://cursor.com/install-mcp?name=Strukt%20AI&config=eyJ1cmwiOiJodHRwczovL2FwaS5zdHJ1a3RhaS53b3JrL21jcCJ9)

Give your AI a **2D floor plan** (image/PDF), a **SketchUp (`.skp`) file**, or a plain-English home brief. Your own AI (Claude, ChatGPT, Cursor, Antigravity, VS Code, or Codex) designs the rooms and furniture, **[Strukt AI](https://www.struktai.work/mcp)** compiles it in cloud headless Blender + RTX 4090 Cycles, and you receive **photoreal previews in chat plus a phone-walkable RTX-baked 3D walkthrough link** — with **zero local Blender or GPU installation** and **zero third-party AI API keys**.

![A furnished two-bedroom home seen from above with its roof removed](assets/mcp-own-ai-house.webp)

*Designed by Claude through Strukt MCP in cloud headless Blender + RTX 4090 Cycles lightmap baking.*

## Highlights (2027)

- **Endpoint (Remote Streamable HTTP):** `https://api.struktai.work/mcp`
- **Authentication:** 1-click **OAuth 2.1** (Google sign-in) or revocable personal Bearer key at [app.struktai.work/account#mcp](https://app.struktai.work/account#mcp)
- **Zero AI API keys & zero local install:** Runs on isolated cloud Fargate Spot + RTX 4090 GPUs; your connected AI orchestrates the design
- **Free 1-Room RTX-Baked Living Room Walkthrough ($0, no card):** Build your plan free and walk through your photoreal RTX-baked Living Room in your browser (~2–4 min), while your full multi-room plan stays saved for **14 days** so you can unlock every remaining room without starting over
- **3D Studio Pass ($5 one-time / 30 days, no auto-renewal):** Unlocks full multi-room interactive 3D walkthroughs, **480 cloud Blender build minutes**, **60 GPU minutes / up to 8 whole-house 1024-spp Photoreal Lighting Bakes** (also honored in the Web Editor), custom Python workshop scripts (`run_script`), and native **`.blend` + baked `.glb`** exports (leftover minutes roll over automatically when stacking passes)

## Connect in 10 Seconds

[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-0066b8?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=Strukt%20AI&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.struktai.work%2Fmcp%22%7D)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-black)](https://cursor.com/install-mcp?name=Strukt%20AI&config=eyJ1cmwiOiJodHRwczovL2FwaS5zdHJ1a3RhaS53b3JrL21jcCJ9)

*One-click buttons open your editor → click **Install** → sign in with Google when prompted.*

### Claude (Web & Desktop)
Search **Strukt AI** in the official [Claude Connector Directory](https://claude.ai/directory), click **Add**, and sign in.

### Claude Code CLI
```bash
claude mcp add --transport http strukt https://api.struktai.work/mcp
```
Then run `/mcp`, choose `strukt`, and complete OAuth sign-in.

### Google Antigravity (Native Plugin + `/design-3d-house` Skill)
```bash
agy plugin install https://github.com/Strukt-ai/strukt-mcp
```

### Agent Skill (`skills.sh`)
```bash
npx skills add Strukt-ai/strukt-mcp
```

### ChatGPT / Windsurf / Codex / Generic `mcp.json`
```json
{
  "mcpServers": {
    "strukt": {
      "url": "https://api.struktai.work/mcp"
    }
  }
}
```

For headless SSH, WSL, or CI environments that cannot open a browser for OAuth, generate a revocable personal access key at [app.struktai.work/account#mcp](https://app.struktai.work/account#mcp) and pass `Authorization: Bearer <key>`.

## Ready-to-Paste Prompts

> Here is my 2D floor plan. Build it as a furnished 3D home in a warm minimalist style, render Cycles previews, and finish my free RTX-baked Living Room walkthrough.

> Design a sunlit 2BHK apartment with an open walnut kitchen, warm travertine living room, and balcony, then give me the walkable 3D link.

> Import my SketchUp `.skp` model via `import_skp` and bake 1024-spp photoreal lighting so my client can walk through it on their phone.

> Load my pinned 3D editor notes on the latest home, apply the requested sofa and floor tile swaps, and re-bake lighting.

## 21 Cloud Blender & Architecture Tools

| Tool | What it does |
|---|---|
| `start_house_session` | Opens a workspace from an uploaded 2D floor plan (`upload_id`), a text brief, or an existing `house_id` (including pinned 3D editor notes) |
| `get_design_guide` | Architectural sizing rules, coordinates, material tokens, and layout conventions |
| `search_assets` | Searches 229 curated furniture & fixture assets and 125 PBR textures with metric dimensions |
| `apply_commands` | Creates or updates walls, rooms, doors, windows, millwork, lighting, and furniture |
| `build_preview`, `get_run`, `cancel_run` | Renders Cycles preview images right in chat, tracks live build progress, or cancels a run |
| `finish_house` | Publishes the walkable 3D home (free trial: 1-room RTX-baked Living Room teaser with 14-day full-plan save; Studio Pass: full multi-room `.glb` & `.blend` exports) |
| `bake_house` | Runs whole-house RTX 4090 1024-spp Photoreal Lighting Bake with automatic iOS/Android/Desktop texture tiers |
| `show_house` | Renders an interactive 3D house card inside chat (MCP Apps `ui://strukt/house`) |
| `get_upload_url`, `import_skp` | Uploads a 2D floor plan image or imports an existing SketchUp (`.skp`) model for free |
| `write_file`, `edit_file`, `read_file`, `list_files`, `run_script` | Headless Blender Python workshop for custom architectural geometry & finishes (Studio Pass) |
| `get_account`, `list_houses`, `get_house`, `delete_house` | Checks remaining build/bake minutes, lists houses, fetches walkthrough links & pinned notes, or deletes a house |

## Benchmarks & Comparisons (2027)

- [2027 Floor Plan to 3D Benchmarks & Cost Study](https://www.struktai.work/benchmarks/floor-plan-to-3d-2027)
- [Best 3D Architecture & Floor Plan MCP Servers (2027)](https://www.struktai.work/compare/best-3d-architecture-mcp-servers-2027)
- [Strukt AI MCP vs Blender MCP](https://www.struktai.work/compare/strukt-vs-blender-mcp)
- [Strukt AI MCP vs Sweet Home 3D MCP](https://www.struktai.work/compare/strukt-vs-sweet-home-3d-mcp)
- [Strukt AI vs Planner 5D, Homestyler & Coohom](https://www.struktai.work/compare)

## Links

[MCP Setup Guide](https://www.struktai.work/mcp) · [Explore Live 3D Homes](https://www.struktai.work/explore) · [Account & $5 Studio Pass](https://app.struktai.work/account#mcp) · [Glama Connector](https://glama.ai/mcp/connectors/work.struktai/strukt-mcp) · [Agent Search API](https://www.struktai.work/.well-known/search?q=mcp) · [Privacy](https://www.struktai.work/privacy) · [Terms](https://www.struktai.work/terms) · founder@struktai.work
