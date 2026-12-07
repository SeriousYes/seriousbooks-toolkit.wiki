# Stat tracker

**Stat tracker** reads the LitRPG boxes in your chapters in order and follows each character's levels, attributes, gold, skills and inventory. It is plain arithmetic: no AI, no key.

![The stat tracker](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/stat-tracker.png)

## What it reads

Status sheets (`stats`), `levelup`, `skill`, `item` and `system` boxes. Name the character in the box title (`` ```stats Wren Tolliver ``) or with a `Character: Wren Tolliver` row. A box with no name belongs to the character named most recently, and a first name such as "Wren" is matched to one longer name that contains it.

| You write | It understands |
|---|---|
| `Strength: 12` | the value is now 12 |
| `Strength: +3`, `Gold: -20`, or a line `+3 Strength` | a change of +3 or -20 |
| `Strength: 15 (+3)` | now 15, a change of +3 |
| `Level: 4 -> 5` | from 4 to 5 |
| `New skill: Shadowstep`, or a `skill Shadowstep` box | a skill is gained |
| `New item: Rope x2`, or an `item Brass Key` box | items are gained |
| `Used: Brass Key` (also `Lost`, `Consumed`) | an item is used up |
| `Inventory: Rope x2, Lamp` | what the character carries |

## Warnings

- A number that is not the earlier value plus the changes in between (it shows the sum).
- A level that goes down.
- An item used but never gained (or used more times than gained).
- A skill listed but never gained.
- Gold below zero.

Things that go up and down all the time (HP, MP, XP, stamina) are shown but never warned about. Change that list with `litrpg_tracker: {volatile: [hp, mp]}` in `book.yaml`.

## Using the page

- Pick a **character** at the top. The tables show levels, stats and gold, skills, and inventory, with chapter columns. The change is in small type; grey is a carried value; orange is a warning.
- **Open in editor** jumps to the line in the chapter.
- **Mark as fine** hides a warning.
- **Correct this...** (or **Corrections and notes**) records things that happened off the page: a stat set at the start of a chapter, an item or skill gained, or a note.

Corrections, notes and hidden warnings are kept in `litrpg-tracker.yaml` next to `book.yaml`.

## Leave a box out

Put `track=off` after the box word: `` ```system track=off Keeper's Notice ``. The box still appears in your book; only the tracker skips it.

From a terminal: `seriousbooks tracker book.yaml` (`--character Wren`, `--warnings`).
