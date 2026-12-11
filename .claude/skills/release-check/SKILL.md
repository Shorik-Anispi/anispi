---
name: release-check
description: Pre-release gate before a new Soul Masters build goes to the live GitHub Pages app or the live artifact: save compatibility, service-worker cache name, playtest, backup, and Riccardo's go-ahead. Use whenever a build is about to replace index.html in this repo.
argument-hint: "<path to new offline build html>"
---

# Release check

Loosely based on the release-checklist skill in Claude Code Game Studios (MIT, see `.claude/THIRD_PARTY_NOTICES.md`),
cut down to what this one-file game needs.

Run every step; report each as PASS, FAIL or NOT ASSESSED. Any FAIL blocks the release.

1. **Right base.** The new build was made from the current live build (compare sha256 with the one in
   project memory or `knowledge/soul-masters.html`). A build made from an older copy loses work.
2. **Saves.** `SAVE='soulmasters8'` is unchanged. Every field the old build saves is still read by the new
   one, or has a migration. Load a save from the current live build in the new build: team, coins, Sigils,
   position and items survive, and no page errors appear.
3. **Offline build.** Fonts and three.js are inlined (no request to cdnjs or Google Fonts at runtime).
   Rebuilt with `offline/inline.py` (or `inline2.py`) then `offline/mkpwa.py`.
4. **Cache name.** `sw.js` cache `C` changed with the build (it follows the sha); otherwise players keep the
   old game. `FILES` still lists every file the app needs.
5. **Playtest.** Run `/playtest` on the offline build. All checks PASS.
6. **Backup.** The previous live build is saved in `backups/` in the project files with the date in its name.
7. **Bible.** Any new rule or number has an updated Bible section ready for Riccardo.
8. **Go-ahead.** Pushing to `main` changes the game for every player: push a branch, open a pull request,
   and merge only after Riccardo says yes.
