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
furnished, walkable 3D home.

## Workflow

1. **Check account & existing houses first when relevant**
   - Call `get_account` if the user asks about remaining build minutes, bake
     allowance, or pass status.
   - Call `list_houses` or `get_house(house_id)` when modifying an existing home.
2. **Start a session**
   - **From a floor plan image:** call `get_upload_url` (`content_type`,
     `size_bytes`), upload the file via HTTP `PUT`, then call
     `start_house_session(upload_id=..., brief=...)`.
   - **From a text brief:** call `start_house_session(brief=...)`.
   - **To edit an existing house (including pinned 3D editor notes):** call
     `start_house_session(house_id=...)`. If the response includes
     `editor_notes`, apply every pinned note using its exact Blender Z-up
     coordinates (`click_point_blender`), `object_name`, `material_name`, and
     any auto-staged `upload_id` / `workspace_path` swatch or reference photo,
     leaving unmentioned rooms intact.
3. **Design & inspect before finishing**
   - Call `get_design_guide` (`overview`, `structure`, `contents`, `materials`,
     `workshop`) to follow exact command schemas, sizing, and the 800,000-triangle
     / 60 MB geometry budget.
   - Use `search_assets` to place real catalog furniture instead of sculpting
     dense custom meshes.
   - Build structure with `apply_commands` and bespoke architectural details
     with `write_file` + `run_script`.
   - Call `build_preview` and inspect rendered images via `get_run` to catch
     gaps, overlaps, or lighting issues before finalizing.
4. **Finish, show, and optionally bake**
   - Call `finish_house(session_id=...)` to publish the 3D GLB, `.blend`, and
     renders to the user's Strukt account.
   - Call `show_house(house_id=...)` to display the interactive house card and
     share the editor (`workflow_url`) and walkthrough (`viewer_url`) links.
   - When the user asks for photoreal lighting, call `bake_house(house_id=...)`
     (or remind them they can click **Bake Lighting** directly inside the 3D
     Editor using their included MCP Pass bakes).
