# Book Settings

**Book settings** is where you edit the title, author, description, copyright, front and back matter and other details of the open book. They are stored in `book.yaml` in the book folder.

![Book settings for the sample book](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/settings.png)

## What is on the page

- **Metadata** — title, subtitle, author, language, description, version and the **Store** the book is checked for (KDP, Apple, Kobo, Google, Draft2Digital or generic).
- **Copyright and license** — holder, license (all rights reserved, Creative Commons or your own wording) and extra lines.
- **Matter text** and **Front and back matter** — dedication, about the author and the other pages, each with an On/Off switch. See [[Front and Back Matter]].
- **AI usage page** — an optional page that says how AI was used.
- **Grok (optional)** — a **Continuity model** for Grok reviews. See [[Grok Features]].

Each field has a small **?** tip. Hover over it, or move the keyboard focus to it, to read it.

## Saving

**Save settings** rewrites `book.yaml`. Comments in that file are not kept; a copy of the previous file is saved as `book.yaml.bak`.

## Master defaults

Under many fields a small line tells you where the value comes from:

- **Using the master default: ...** — the book has no value of its own.
- **Set for this book. Master default: ...** — the book overrides it. **Use master default** removes the book's own value.
- **Built-in default.** — nothing is set anywhere.

**Save as master default** makes the value in the field the default for every book. Title, subtitle, description and version have no master default, because they are different for every book. See [[Master Settings]] and [[book.yaml reference]].

![Book settings showing which values come from the master defaults](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/master-defaults-book.png)
