# Master Settings

**Master settings** (under Account in the sidebar) is the one place for details you reuse in every book: your author name, copyright, Also By list, AI usage defaults and more. A book's own settings always win over the master.

![Master settings, Author tab](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/master/docs/images/master-settings.png)

## Location

Shows the **master folder**. On Windows it is usually `C:\Users\YourName\_master` or inside `C:\Users\YourName\seriousbooks`. **Change location** picks another folder.

## Tabs

| Tab | What it holds | File in the master folder |
|---|---|---|
| Author | Legal name, pen name, name on copyright, bio, photo, website, newsletter, social links | `author.yaml` |
| Copyright | License, your exact wording, holder, year, extra lines | `copyright.yaml` (or `copyright.md`) |
| Also By | Your list of books, flat or grouped by series; each book leaves itself out | `also-by.yaml` |
| AI usage | Default AI usage page | `ai-usage.yaml` |
| Book defaults | Any other `book.yaml` setting as a default for all books | `defaults.yaml` |
| Typography defaults | Theme, fonts and sizes shared by every book | `typography.yaml` |
| Reusable pages | Pages such as about-the-author, newsletter, afterword | `pages/*.md` |

All files are optional.

## The order of settings

For each setting the toolkit uses, in this order:

1. **The book's own value** in its `book.yaml`
2. **Your master default** (master folder, or the setup profile)
3. **The built-in default** of the toolkit

So a master default only fills in what a book does not set itself, and books you already have keep working as before. In [[Book Settings]], **Save as master default** and **Use master default** move a value between the book and the master.

Example: to leave the Dedication off in every book unless a book turns it on, put this in **Book defaults**:

```yaml
sections:
  dedication: false
```

![The Book defaults card in Master settings](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/master-defaults-card.png)

## How a book finds the master folder

First match wins:

1. `master: ../_master` in that book's `book.yaml` (`master: false` means "do not use a master")
2. The environment variable `SERIOUSBOOKS_MASTER`
3. The setup profile (set with **Change location**)
4. A folder named `_master` next to the book or in a parent folder

From a terminal, `seriousbooks master show my-book` prints every value and where it came from.
