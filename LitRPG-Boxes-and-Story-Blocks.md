# LitRPG Boxes and Story Blocks

Write a simple block in a chapter and the toolkit draws it the right way for each place the chapter goes: the EPUB, the paperback, Royal Road and other sites. You never touch HTML.

In the chapter editor, pick a kind next to **Insert a LitRPG box or story block** and press **Insert** to get a sample to change.

![The chapter editor with the Insert a LitRPG box menu](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/chapter-editor-box.png)

## How a block is written

A block starts with three backticks and a word, and ends with three backticks. `:::` works in place of the backticks (handy in Word files, where each line is its own paragraph).

````text
```quest Goblin Hunt
Objective: Clear the cellar
Reward: 50 XP
You have accepted the quest.
```
````

- **LitRPG kinds:** `system` (also `sys`, `notification`), `stats` (also `sheet`, `status`), `quest`, `levelup` (also `level-up`), `skill`, `item`.
- **Story block kinds:** `chat` (text messages; also `sms`, `texts`, `dm`), `letter` (also `note`, `memo`, `email`), `sign` (also `inscription`, `plaque`, `banner`, `engraving`).
- A plain code block such as `` ```python `` is left alone.
- **Title:** after the kind, on the first line of the box, or as `# Title` or `[Title]`.
- **Lines:** `Key: Value` is a row; a line with no colon is a centred message; `- ` makes a bullet; `---` is a divider.
- **One-off look:** add `style=double` (or `box`, `console`, `plain`) after the kind.

![An EPUB chapter with a system box and a quest box](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/epub-statbox-light.png)

## Text messages

````
```chat Wren and Hobb
Wren: The lamp is out. Did you do this?
Hobb (8:14 pm): No.
[8:15 pm]
Wren: Which gull?
```
````

- Words after `chat` are a heading. A line in square brackets is a note in the middle.
- A time in brackets after a name is a small time stamp. A line with no name continues the last sender.
- The first person is on the left, the second on the right. `me=Wren` puts that person on the right (`me="Mira Vance"` for a name with a space).
- Every message shows the sender's name in words, so it works for screen readers and in black and white.

## Letters and notes

````
```letter Tuesday evening
Dear Hobb,

The lamp is out.

-- Wren
```
````

Words after `letter` are a date line. A last paragraph starting with `--` is the signature.

## Signs and inscriptions

````
```sign Lamp Room Rules
NO LANTERNS PAST THE SECOND STEP
---
By order of the Marrow Bay Harbor Board
```
````

Each line is centred in a frame; `---` draws a line.

![A letter and a text conversation in a dark-mode reader](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/story-epub-2-dark.png)

## Where each one goes

| Place | What you get |
|---|---|
| eBook (EPUB) | Thin frames and outlines only, no colours of their own, so they work on e-ink, sepia and dark mode. Passes epubcheck. |
| Paperback PDF | Framed tables, rounded outlines for messages, a framed sign. |
| Royal Road | A small table with its own background and text colours (kept by Royal Road), a block quote for letters. |
| AO3, Substack, Patreon | A plain block quote with bold labels or names. |
| Scribble Hub, Wattpad and other plain-text sites | Simple lines such as `[ Goblin Hunt ]` or `Wren: The lamp is out.` |

## Choosing the look

- **Default look:** on [[Typography]] choose a **LitRPG box style**: box, double, console or plain. In `book.yaml`: `litrpg: {box_style: double, royalroad_width: 80}`.
- **Saved box styles:** on [[Typography]], under **Saved box styles**, name a look (for example `ember`) with a frame and a background colour, then use `style=ember` after the box word. If a text colour would be hard to read, the toolkit says so and does not save it. A name that is not saved gives a build warning and the default look.

![Saved box styles](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/box-styles.png)

## Save a box as a picture

On the [[Serial]] page press **Preview** on a chapter, scroll to **Save a box as a picture**, choose the page colour behind it (dark, light or transparent) and press **Save as picture**. The PNG goes to `output/pictures/`. From a terminal: `seriousbooks box-png book.yaml --chapter 2 --box 1`.

![A text conversation saved as a picture](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/png-export.png)

## Tracking stats

The [[Stat tracker]] reads stats, level-up, skill and item boxes. Add `track=off` after the box word to leave a box out of the tracker.
