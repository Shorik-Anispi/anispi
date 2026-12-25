---
paths:
  - "**/*.gdshader"
  - "**/*.gdshaderinc"
---

# Godot shaders

Adapted from Claude Code Game Studios (MIT, see `.claude/THIRD_PARTY_NOTICES.md`).

- Our web builds use the **GL Compatibility** renderer on phones: keep shaders cheap and test them there.
- Name files `<type>_<category>_<name>.gdshader` (`canvas_fx_heat_haze.gdshader`, `spatial_env_water.gdshader`).
- Give uniforms clear names and hints (`source_color`, `hint_range`), and group them with `group_uniforms`.
- Start each file with a one-line comment saying what it is for. Comment non-obvious maths.
- No magic numbers: use named constants or uniforms.
- Use `mediump` where full precision is not needed. Keep texture reads few and never inside loops.
- Prefer `step()`, `smoothstep()` and `mix()` over branches in fragment shaders. Blur in two passes.
