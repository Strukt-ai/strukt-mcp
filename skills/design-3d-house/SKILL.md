---
name: design-3d-house
description: >-
  Design, iterate on, and bake furnished 3D homes from a 2D floor plan,
  SketchUp (.skp) model, or text brief using the Strukt AI MCP server. Use when
  the user wants to build a 3D house, convert a floor plan to 3D, apply pinned
  3D editor notes to an existing Strukt house, or run a photoreal lighting bake.
---

# Design & Edit 3D Homes with Strukt AI

Use the connected `strukt` MCP server (`https://api.struktai.work/mcp`) to turn
a 2D floor plan, SketchUp model, or written architectural brief into a
furnished, RTX-baked walkable 3D home.

## Scope

This server is purpose-built for **architectural homes, apartments, villas, and
interiors** (from 2D floor plans, `.skp` models, or room briefs). Do not use it
to build standalone non-architectural props (vehicles, food, characters).

## Workflow

1. **Check account & existing houses first when relevant**
   - Call `get_account` to see whether the user is on the **free trial** (1-room
     RTX-baked Living Room walkthrough with 14-day full-plan save) or an active
     **$5 / 30-day Studio Pass** (full multi-room houses, custom Python scripts,
     and `.blend` + baked `.glb` exports).
   - Call `list_houses` or `get_house(house_id)` when modifying an existing home.
2. **Start a session**
   - **From a floor plan image:** call `get_upload_url` (`content_type`,
     `size_bytes`), upload the file via HTTP `PUT`, then call
     `start_house_session(upload_id=..., brief=...)`.
   - **From a text brief:** call `start_house_session(brief=...)`.
   - **From a SketchUp `.skp` file:** call `import_skp` (free cloud import).
   - **To edit an existing house (including pinned 3D editor notes):** call
     `start_house_session(house_id=...)`. Apply every pinned note using its exact
     Blender Z-up coordinates (`click_point_blender`), `object_name`,
     `material_name`, and any auto-staged swatch or reference photo, leaving
     unmentioned rooms intact.
3. **Design & inspect before finishing**
   - Call `get_design_guide` (`overview`, `structure`, `contents`, `materials`)
     to follow exact command schemas, named rooms (required on free trials so
     the primary Living Room can be extracted), and geometry budgets.
   - Use `search_assets` (229 furniture assets, 125 PBR textures) to place real
     architectural furniture with `apply_commands`.
   - On an active Studio Pass, you may also use `write_file` + `run_script` for
     bespoke architectural details (note: `.py` custom scripts are disabled on
     free trials).
   - Call `build_preview` and inspect rendered images via `get_run` to verify
     layout and lighting before finalizing.
4. **Finish, show, and bake**
   - Call `finish_house(session_id=...)`:
     - On a **free trial**, Strukt automatically compiles & RTX-bakes the
       primary **Living Room** as a shareable phone/desktop walkthrough while
       preserving the full multi-room house document for 14 days.
     - On a **Studio Pass**, Strukt publishes the complete multi-room `.glb`,
       `.blend`, and renders to the user's Strukt account.
   - Call `show_house(house_id=...)` to display the interactive house card and
     share the walkthrough (`viewer_url`) and editor (`workflow_url`) links.
   - For whole-house 1024-spp photoreal lighting on Studio Pass homes, call
     `bake_house(house_id=...)` (or let the user click **Bake Lighting** inside
     the 3D Editor using their included MCP Pass bakes).
