---
name: bible-check
description: Find places where the Soul Masters game code and the Game Bible disagree (names, numbers, areas, characters, items, careers, Sigil limits). Use after a build changes content, or before updating the Bible.
argument-hint: "[full | section number | name of an Anispi, area, character or item]"
---

# Bible check

Adapted from the consistency-check skill in Claude Code Game Studios (MIT, see `.claude/THIRD_PARTY_NOTICES.md`).
The Game Bible is the design source of truth; the code is what players get. This finds where they drift.

## 1. Load
- Read the Bible's heading list first (`grep -n '^#'`), then only the sections in scope.
- Grep the code for each name or number instead of reading the whole file (it is several MB).
If either file is missing, report **NOT ASSESSED** and stop.

## 2. Compare, per item in scope
- **Names:** Anispi lines and forms, areas, characters, items, careers (all start with "Soul"), moves.
  Also check the game's own words are used: Anispi, Soul Space, Soul Bond Power, Soul Sigils, Soul Coins,
  Soul Center, Soul Shrine.
- **Numbers:** Sigil table, shop prices, coin formulas, bond and SBP rules, rarity and growth tables.
- **Existence:** things in the Bible missing from the code, and things in the code missing from the Bible
  (except section 16, "Not built yet").
- **IP renames:** nothing from the old names listed in section 17 still appears in player-facing text.

## 3. Report
```
## Bible check: <scope>
| Item | Bible says | Code says | Where (line/section) | Which is right? |
```
Mark "Which is right?" as `code` (Bible is out of date), `Bible` (code bug) or `ask Riccardo`.
For every `code` row, draft the replacement Bible section so Riccardo can paste it in.
Do not edit the code or the Bible here unless asked.
