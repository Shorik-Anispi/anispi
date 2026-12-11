---
name: playtest
description: Run the automated Soul Masters playthrough (opening, battle, bonding, healing, menus, Sigil battle, saves) on a build and report pass/fail, or turn Riccardo's own play notes into a structured playtest report. Use before handing over any change.
argument-hint: "[<path to game html> | notes <path or pasted notes>]"
---

# Playtest

Adapted from the smoke-check and playtest-report skills in Claude Code Game Studios
(MIT, see `.claude/THIRD_PARTY_NOTICES.md`).

## Mode A: automated playthrough (default)
1. Find the newest full playtest script: `v11/test/play5.js` (online build) or `offline/play5off.js`
   (offline build) in the project files. Usage: `node play5.js <game.html> <outdir>`. It takes about
   28 minutes, so write output to a file and read it at the end.
2. Setup: Playwright from `/opt/node-tools/node_modules/playwright`, browsers in `/opt/pw-browsers`.
   cdnjs is blocked in the container: route `**/three.min.js` to a local copy (`npm pack three@0.128`).
   Tests set `localStorage sm_txt=0` for instant text; the save key is `soulmasters8`.
3. The run must cover, at minimum: the opening, a wild battle, a Soul Bond attempt, healing at a
   Soul Center, the menus, a Sigil battle, losing, and loading an older save. If the script does not
   cover something the change touched, add a check for it.
4. Report every check as PASS, FAIL or NOT RUN, with the script's detail text. Page errors count as FAIL.
   NOT RUN is never a pass. Then one line on what a person should still look at on a phone
   (touch, layout, sound), because the script cannot judge those.

If the script is missing, say which one and fall back to a short manual Playwright run of the
minimum list above, marking anything you could not reach as NOT RUN.

## Mode B: play notes -> report
Turn Riccardo's notes (often voice dictated) into:
```
## Playtest report — <date>, build <version>, <device>
What worked | Pain points (High/Med/Low) | Confusing moments | Delights
Bugs: | # | What happened | Where | Severity | Can repeat? |
Balance feel: too easy / right / too hard, and where
Top 3 to fix next
```
Something that breaks (crash, stuck, lost save, wrong number) goes under Bugs, not pain points.
Flag any note that contradicts the Game Bible. Do not start fixing until Riccardo picks what to fix.
