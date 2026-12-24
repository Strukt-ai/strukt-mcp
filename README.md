# Strukt AI MCP Server

Give your AI a floor plan, or describe a home. It designs the house, [Strukt AI](https://www.struktai.work/mcp) builds it, and you get a link to walk through it in your browser.

![A furnished two-bedroom home seen from above with its roof removed](assets/mcp-own-ai-house.webp)

*Designed by Claude through this connection in 18 minutes, from a written description.*

- **Address (Streamable HTTP):** `https://api.struktai.work/mcp`
- **Sign-in:** in your browser, once (OAuth 2.1)
- **AI key:** not needed. Your own AI app designs the house.
- **Price:** $5 for a 30-day MCP Pass. It is a one-time payment and does not renew. You can connect and look around without it.

## Connect

[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-0066b8?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=Strukt%20AI&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.struktai.work%2Fmcp%22%7D)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-black)](https://cursor.com/install-mcp?name=Strukt%20AI&config=eyJ1cmwiOiJodHRwczovL2FwaS5zdHJ1a3RhaS53b3JrL21jcCJ9)

*One-click buttons: opens your editor → click **Install** → sign in with Google when prompted.*

**Google Antigravity:** install as a native plugin (MCP server + `/design-3d-house` skill), then sign in with Google when prompted:

```bash
agy plugin install https://github.com/Strukt-ai/strukt-mcp
```

**Claude and ChatGPT:** add a custom connector with the address `https://api.struktai.work/mcp`, then sign in.

**Claude Code:** run this, then type `/mcp`, choose strukt and sign in.

```bash
claude mcp add --transport http strukt https://api.struktai.work/mcp
```

**Other editors (`mcp.json`):**

```json
{
  "mcpServers": {
    "strukt": {
      "url": "https://api.struktai.work/mcp"
    }
  }
}
```

If your app can't open the sign-in, make an access key on your [account page](https://app.struktai.work/account) and send it as `Authorization: Bearer <key>`.

## Try it

> Here is my floor plan. Build it as a furnished 3D home with a warm, modern interior and give me the link to walk through it.

> Design a two-bedroom house with an open kitchen and a covered terrace. Show me pictures before you finish it.

> Make the living room walls darker and swap the dining table for a round one.

## Tools

**Your AI designs the house (no AI key)**

| Tool | What it does |
|---|---|
| `start_house_session` | Starts a house, from a floor plan or a description |
| `get_design_guide` | The design rules and sizes your AI works with |
| `search_assets` | Finds furniture in the library |
| `apply_commands` | Adds or changes walls, rooms, openings and furniture |
| `write_file`, `edit_file`, `read_file`, `list_files`, `run_script` | Blender Python, for anything the commands don't cover |
| `build_preview`, `get_run`, `cancel_run` | Builds preview pictures, follows a build, stops it |
| `finish_house` | Makes the finished house and its walk-through link |
| `delete_house` | Deletes a finished house |

**Strukt builds from your plan (on your own Gemini or OpenAI key)**

| Tool | What it does |
|---|---|
| `create_house`, `revise_house` | Builds a furnished house from a floor plan, and changes it. The key stays in your own `.env`, goes along with each build, and is never saved |

**For every house**

| Tool | What it does |
|---|---|
| `get_account`, `list_styles`, `list_houses`, `get_house` | Your minutes, the styles, your houses and their links |
| `get_upload_url`, `import_skp` | Uploads a floor plan or an existing SketchUp model |
| `show_house` | Shows the house as a card in the chat, in apps that support MCP Apps |
| `bake_house` | Photoreal lighting for the whole house |
| `create_cinema_video`, `get_cinema_video` | A 25-second film of the house ($5, separate from the pass) |

## Links

[Setup guide](https://www.struktai.work/mcp) · [Privacy](https://www.struktai.work/privacy) · [Terms](https://www.struktai.work/terms) · hello@struktai.work
