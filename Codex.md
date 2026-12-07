# Codex

**Codex** lists the characters, places and other recurring names in your chapters. It works offline, uses no AI, and never changes your chapters.

![The Codex page](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/codex-names.png)

## The list

- The toolkit finds capitalised names (such as *Old Hobb* or *Marrow Bay*) and counts them: how many times, in how many chapters, first and last chapter, and a small chart.
- It guesses whether a name is a character, a place or something else. It can be wrong; treat the list as a first draft.
- **Search** finds a name, alias or note. **Type** narrows the list.
- Pronouns and contractions such as "I'm" are not glued onto a name, and a possessive "'s" does not make a second entry.

## One entry

Click a name to see every mention with the words around it. **Edit chapter** opens that chapter.

![One codex entry](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/codex-entry.png)

**Edit this entry** lets you change the **Name**, **Type**, **Also called** (aliases) and **Notes**. **Save changes** writes to `codex.yaml`; the mentions, list and timeline are searched again straight away. If you rename an entry to a name that already exists, the two become one.

Other buttons: **This isn't a name** hides a word, **Count together with...** merges two spellings, **Add a name by hand** adds something the toolkit missed.

## Rename in all chapters

See [[Codex and Dramatis Personae]].

## Timeline

Switch to **Timeline** to see the book chapter by chapter: names that appear for the first time, the busiest names, and story moments you tag yourself. Pick a chapter, type a short title and press **Add event**.

![The Codex timeline](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/codex-timeline.png)

## Import and export

- **Import from series bible** adds characters and places from `output/grok-bible.md` or your dramatis personae, without replacing your own entries.
- **Export codex.md and .csv** writes `output/codex.md` and `output/codex.csv`.

Your corrections are kept in `codex.yaml` next to `book.yaml` (a `.bak` copy is kept). From a terminal: `seriousbooks codex book.yaml`.
