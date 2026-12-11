# Godot setup for Riccardo's projects

Soul Masters itself stays a single HTML file. This folder is for Godot experiments and future games.
Read it before any Godot work; the Godot agents (`godot-specialist`, `godot-gdscript-specialist`,
`godot-shader-specialist`) and the `/godot-build` skill point here.

## Our defaults
- **Engine:** Godot 4.7.2 stable, **GDScript** by default (the C# and GDExtension agents exist for later, but use them only if a project really needs it:
  C# web export is limited and both add a build step).
- **Target:** phone browser first. Web export, **GL Compatibility** renderer, **no threads**
  (`variant/thread_support=false`, so no special server headers are needed), canvas resize policy 2.
- **Controls:** touch first (D-pad, A/B, tap-to-walk) plus keyboard.
- **Look:** art comes from Gemini or Canva pictures; Godot adds lighting, particles, shaders and puppets.
  Animation follows the animation rules in project memory (`soul-masters-animation-rules`): each move's
  effect matches the move, body parts never come loose, animation feels alive.
- **Design source of truth:** the project's design doc (the Game Bible for Soul Masters).

## What we learned in the Soul Masters test port (9 Dec 2026)
Full write-up: `godot-test/README.md` in the project files (source in `godot-test/source/`).
- Not faster than the HTML game; download about 13 MB compressed (HTML is 4.5 MB gzipped), about 2 s load, needs WebGL2.
- Gains: bone rigs and cut-out puppets, particles, shaders (glow, heat haze), screen shake, tile maps, native apps later.
- A full cut-out puppet takes about half a day per Anispi. Plan if we switch: full puppets for starters,
  Heroic and Legendaries; shared rigs by body type for the rest; about 8 effect kinds recoloured per element.
- GDScript gotcha: `:=` cannot infer a type from a Variant (e.g. a Dictionary value); use `=` or an explicit type.
- The game publishes its state as `window.__gs` (JSON) so Playwright tests can read it.
- claude.ai artifacts do not serve `.pck` or `.gz` and cap files at 32 MiB: `tools/pack.py` stores the
  engine and pck as gzip+base64 `.txt`. Republish only the files that changed.
- Offline iPhone home-screen app is plausible (iOS 16+) but untested on a real phone. App Store needs a Mac and $99 a year.

## Version reference
`reference/` holds notes on Godot 4.4 to 4.7 changes (from Claude Code Game Studios, MIT). Claude's
training may predate 4.5, so check `reference/breaking-changes.md` and `reference/deprecated-apis.md`
before using an API you remember, and mark anything not covered there as unverified.
