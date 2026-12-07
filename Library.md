# Library

**Library** (top of the sidebar) shows all your books in one table, grouped by series.

![The Library page with books grouped by series](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/master/docs/images/library.png)

1. In **Library folder**, choose the folder that holds your books (for example `C:\Users\YourName\seriousbooks`).
2. Press **Load library**.

Every folder under it that has a `book.yaml` is a book. The table shows:

- **#** — the book's number in its series (the `number:` setting)
- **Title** — click a title to open that book
- **Status** — drafting, review, published, or your own word (`status:` in `book.yaml`); "not a toolkit project" means the book is only in your Also By list
- **Chapters** and **Words**
- **Last build** — when the EPUB was last built
- **Check** — the result of the last store check

Use **Search by title**, **Series** and **Status** to narrow the list. **New book** starts the New book wizard (see [[Getting Started]]).

From a terminal: `seriousbooks library ~/books`.
