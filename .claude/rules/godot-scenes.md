---
paths:
  - "**/*.tscn"
  - "**/*.tres"
  - "**/*.uid"
---

# Godot scene and resource files

Adapted from Claude Code Game Studios (MIT, see `.claude/THIRD_PARTY_NOTICES.md`).
The Godot editor writes these files; a broken hand edit can stop a scene loading or drop references silently.

- Never change the `format=` value in the `[gd_scene]` or `[gd_resource]` header.
- Never reuse an `id`: every `[ext_resource]` and `[sub_resource]` id is unique in its file.
- Never copy a node block with its `unique_id=` (Godot 4.6+). Drop it from the copy.
- Never invent a `uid://` value. Leave `uid=` off a new reference and let `godot --headless --path . --import` assign it.
- Never hand-edit TileMapLayer or GridMap cell data; it is encoded.
- Never edit or delete a `.uid` file, and move it with its script or shader when renaming outside the editor.
- After a hand edit, run `godot --headless --path . --import` and run the scene once to confirm it loads without errors.
