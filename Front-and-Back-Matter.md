# Front and Back Matter

Front matter is the pages before chapter 1 (title page, copyright, dedication, contents...). Back matter is the pages after the last chapter (afterword, dramatis personae, about the author, also by...).

Every book the toolkit builds has a **visible Contents page** in the book itself, as well as the reader's own navigation menu.

## The pages, in order

| Where | Pages |
|---|---|
| Front | cover, praise (off unless turned on), title page, copyright, AI usage (off unless turned on), dedication, epigraph, contents, foreword, preface, maps |
| Middle | chapters, with part dividers, interludes and scene breaks |
| Back | afterword, author's note, acknowledgments, dramatis personae, glossary, about the author, also by, sneak peek, follow / links |
| Author-only | world bible, outline, questions, author's dramatis, build-outs (only in the author edition, or when turned on) |

A page is included when it has content, unless you switch it off. Contents, title page and copyright are always built unless you switch them off.

## Where each page comes from

In **Book settings > Front and back matter**, every page has an On/Off switch and a line saying **where its words come from**:

![Front and back matter with file paths and Edit buttons](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/matter-sources.png)

- **File `front/dedication.md`** — the words are in a file in your book. **Edit** opens it in the editor (a backup is kept on save).
- **generated from book.yaml: dedication** — the words come from a setting. **Create from default** writes those words into a file in `front/` or `back/`, and the build uses the file from then on. Nothing is overwritten.
- **Master page** — the words come from a page in your master folder shared by every book. **Edit master page** opens [[Master Settings]]. **Use for all books** saves this page there.
- **generated from your chapter titles (nothing to edit)** — Contents, title page, AI usage, maps, praise and also by are built automatically. A button takes you to where their data is edited.

## Turning pages on or off, and order

```yaml
sections:
  dedication: false      # force off
  glossary: true         # force on
order: [cover, title_page, copyright, contents, chapters, about_author, also_by]
```

## Copyright page

The file or master page holds the wording; the **Copyright** heading, the title and the author line stay automatic.

## Dramatis personae

A simple list, one paragraph per line, for example `**Wren**: apprentice keeper.` You can also create it from the codex: see [[Codex and Dramatis Personae]].
