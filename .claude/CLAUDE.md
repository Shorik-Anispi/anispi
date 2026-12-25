# Soul Masters (Anispi: Bonds of Verdance) — notes for Claude

This repo is the **live GitHub Pages home-screen app** (https://shorik-anispi.github.io/anispi/).
`index.html` is the whole game (offline build, fonts and three.js inlined); `sw.js` caches it.
Anything pushed to `main` goes live for players, so work on a branch and open a pull request.

## Sources of truth
- **Game Bible** (`Soul Masters Game Bible.md`, in the project files under `knowledge/`): every design decision.
  When a change adds or alters a rule, write the updated Bible section for Shorik to paste in.
- **Game code**: the single HTML file (`knowledge/soul-masters.html` in the project files; the offline
  copy in this repo is built from it). Build on it, never from scratch.
- Project files live at `/mnt/project-files/` in claude.ai project threads. If they are not there,
  ask Shorik where the file is instead of guessing.

## House rules
- One HTML file, pixel art drawn in code, touch controls for a phone.
- Style: ancient Greece and Rome, white marble, terracotta, cypress, lavender, amethyst soul light. Ages 14+.
- Game words: Anispi (singular and plural), Soul Space, Soul Bond Power, Soul Sigils, Soul Coins,
  Soul Center, Soul Shrine. Career names all start with "Soul".
- **Never break saves.** The save key is `soulmasters8`. Do not rename it or drop saved fields without a migration.
- New numbers must fit existing systems; say which numbers you chose.
- Ambiguous? Pick a sensible default, build it, say what you chose in one line.
- **This repo is public. Keep personal details out of it:** no real name, email or other personal details in
  files, commits, branch names or pull requests. Call the owner "Shorik". Commit as `Shorik-Anispi` with
  `366948046+Shorik-Anispi@users.noreply.github.com`, and leave the "Requested by" line out of pull requests.
- Reply briefly: what changed, what was tested, anything Shorik needs to know.

## Checks (skills in `.claude/skills/`)
- `/playtest` — automated playthrough (opening, battle, bonding, healing, menus, Sigil battle) or turn play notes into a report.
- `/balance-check` — compare numbers in code with the Bible and the balance targets.
- `/bible-check` — find places where the code and the Game Bible disagree.
- `/release-check` — before pushing a new build here: saves, cache name, tests, backup.

A check that could not run reports **NOT ASSESSED** and says what was missing. Never report a pass
for something that was not actually checked.

## Godot (future projects and experiments)
Soul Masters stays HTML. For Godot work read `.claude/godot/README.md` (our setup and lessons), use the
`/godot-build` skill to install, export and test, and the agents `godot-specialist`,
`godot-gdscript-specialist`, `godot-shader-specialist` (plus `godot-csharp-specialist` and
`godot-gdextension-specialist` if a project ever needs C# or native code). Rules in `.claude/rules/`
load automatically for `.tscn`, `.tres` and `.gdshader` files.
