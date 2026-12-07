# Grok Features (optional)

Grok is optional. Every Grok button works only if you have set an **xAI API key**. Without a key, the toolkit shows a clear message and skips those steps. Builds, local reviews, covers and writing tools still work.

Grok never changes your book on its own. It writes a report or a draft file for you to read.

## Setting your API key

The key is read from an **environment variable** named `XAI_API_KEY`. It is never written into the toolkit, your book folder or the diagnostic log. Do not paste it into `book.yaml`.

1. Create a key at [console.x.ai](https://console.x.ai).
2. On Windows, search the Start menu for **environment variables** and open **Edit environment variables for your account**.
3. Under **User variables**, click **New**. Name: `XAI_API_KEY`. Value: your key. Click **OK**.
4. Quit the toolkit completely (**Quit** in the sidebar, and close the tab). Open it again from the Start menu or Desktop shortcut so it can see the new key.

On a Mac or Linux, add `export XAI_API_KEY=...` to your shell settings file and open a new terminal.

## What uses Grok

| Feature | Where | What it writes |
|---|---|---|
| Draft review with Grok | Build & tools | `output/review-report.md` with timeline and plot-hole notes |
| Store listing copy | Build & tools > Grok drafts | a listing draft |
| Blurb and back cover | Build & tools > Grok drafts | a blurb draft |
| Chapter summaries and synopsis | Build & tools > Grok drafts | summaries |
| Series bible and characters | Build & tools > Grok drafts | `output/grok-bible.md` (the Codex can import it) |
| Cover art background | Cover > Generate cover | a background image |

## Long books

On a long book, Grok first summarizes each chapter, checks continuity in batches of 12 chapters (up to three at a time), then combines the results. Summaries and batch results are saved in `output/.grok-cache`, so a second review of unchanged chapters is faster. Tick **Start Grok review from scratch** to ignore the cache.

![The progress panel during a Grok review](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/job-progress.png)

## Costs

Image generation and chat calls are billed by xAI, not by the toolkit. Check xAI's current prices before a large review or cover art.

## Model

The default model is `grok-4.7` (`grok.model` in `book.yaml`). To use a different model for the continuity step only, set **Continuity model** in Book settings > Grok.
