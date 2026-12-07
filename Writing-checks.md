# Writing checks

**Writing checks** is a second pair of eyes for writing habits. It counts words offline, with no AI and no key, and never changes your chapters.

![Writing checks](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/writing-checks.png)

## What it looks for

| Check | Flags when... (built-in limit) |
|---|---|
| Repeated words | the same word (5+ letters) appears again within 25 words |
| Repeated phrases | the same three-word phrase appears again within 150 words |
| -ly adverbs | more than 10 per 1,000 words in a chapter |
| Filler words | just, really, very, quite, rather, actually, basically, suddenly, literally, simply, totally, completely, definitely more than 3 per 1,000 words; `that` more than 12 |
| Very long sentences | a sentence longer than 40 words |
| Repeated sentence openers | 3 or more sentences in a row start with the same word |
| Dialogue tags | more than 40% of tags (and at least 4) are colourful verbs such as *hissed* instead of *said* or *asked* |

LitRPG boxes and story blocks are left out.

## Using the page

1. Use the chips at the top to see totals per kind, and filter by chapter or check.
2. Each issue shows a snippet with the words highlighted.
3. **Open in editor** (or **Open spot 1, 2, 3**) opens the chapter with the spot selected. **Cancel** or **Save** brings you back.

These are habits, not mistakes:

- **Mark as fine** hides one issue for this book.
- **Ignore "word" everywhere** hides a repeated or filler word in every chapter.
- Both are saved in `writing-ignore.yaml` next to `book.yaml`. Tick **Show ones marked as fine** to see them again.

## Limits

The **Limits** panel at the bottom sets how picky each check is; 0 turns a check off. Each limit says whether it is built-in, a master default or set for this book.

- **Save for this book** writes it to `book.yaml` (`writing_checks:`).
- **Save as master default** makes it the default for all books.
- **Use master default** removes this book's own value.

![The Limits panel](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/writing-limits.png)

From a terminal: `seriousbooks writing book.yaml` (add `--chapter 3`, `--kind ly,filler` or `--summary`).
