# Chapters

**Chapters** lists every chapter with its word count.

![The Chapters list](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/chapters.png)

- **Edit** appears on Markdown (`.md`) and plain text (`.txt`) chapters. It opens the chapter in the toolkit.
- **Open in Word** appears on Word (`.docx`) chapters and opens the file in Word. The toolkit does not edit `.docx` files itself.

![The chapter editor](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/chapter-editor.png)

## The chapter editor

- **Insert a LitRPG box or story block** adds a ready-made sample where your cursor is. See [[LitRPG Boxes and Story Blocks]].
- **Save** writes the chapter and keeps a backup (the last few are kept in `output/.chapter-backups`).
- **Cancel** with unsaved changes asks you to confirm.
- When you arrive from [[Writing checks]], [[Stat tracker]] or [[Codex]], the spot is selected for you, and Cancel or Save takes you back there.

## How chapters are ordered and titled

Chapters are sorted naturally (2 before 10). A title comes from the first `# Heading` (Markdown), the first line followed by a blank line (`.txt`), the first Title or Heading 1 (`.docx`), or else the file name. `***`, `---` or `* * *` on its own line becomes a scene break.
