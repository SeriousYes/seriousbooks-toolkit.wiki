# Codex and Dramatis Personae

The **dramatis personae** page in the back of the book lists the cast. The [[Codex]] can write it for you.

## Rename a name in all chapters

![Editing a codex entry and previewing a rename](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/codex-edit-rename.png)

1. On the Codex page, click the name and open **Rename in all chapters...**.
2. Type the new name. Untick **Match capital letters exactly** if "MIRA" should also change.
3. Press **Preview replacements**. You see every place the name appears, chapter by chapter, and what it would become. Only whole words are replaced ("Wren" does not change "Wrench").
4. Untick any chapter you want to leave alone.
5. Press **Rename in the ticked chapters** and confirm. Each changed chapter is backed up to `output/.chapter-backups` first.

The codex entry is renamed too, and the old name stays as an alias unless you untick **Keep ... as an alias**. Word (`.docx`) chapters cannot be changed here; rename those in Word.

## Create a dramatis personae from the codex

![Choosing codex entries for the dramatis personae](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/codex-dramatis.png)

1. On the Codex page press **Create dramatis personae from codex**.
2. Tick the entries to include. Characters are ticked by default. Entries already listed are marked "already listed".
3. Choose the order: **First appearance** or **Alphabetical**.
4. Press **Create dramatis personae**.

The toolkit writes `back/dramatis-personae.md` with one line per name, `**Name**: note`, using the entry's note as a short description. It points `sections.dramatis_personae.file` at the file, turns the page on, and opens it in the editor.

## Add missing names

If a dramatis personae file already exists, the button reads **Add missing names** (then **Add ticked names**). It adds only the ticked names that are not listed yet, at the end, and never changes text that is already there. A backup is kept.

If your dramatis personae is generated from a list in `book.yaml`, the new file starts with that text, so nothing is lost.

See also [[Front and Back Matter]].
