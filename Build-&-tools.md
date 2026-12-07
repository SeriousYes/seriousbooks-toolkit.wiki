# Build & tools

**Build & tools** runs the toolkit's jobs with buttons instead of typed commands. (The page heading reads "Build and tools".)

![Build and tools](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/build-tools.png)

## Buttons

- **Build EPUB** — writes the ebook into the book's `output` folder.
- **Build EPUB and print PDF** — also writes the paperback interior.
- **Build author edition** — a separate EPUB that also includes your reference notes (world bible, outline and so on).
- **Store check with epubcheck** — KDP-style checks, plus the official EPUB validator if Java and epubcheck are installed.
- **Draft review (local checks)** — repeated words, repeated phrases and an AI-ism list, no API key. For the live version see [[Writing checks]].
- **Draft review with Grok** — adds timeline and plot notes; needs an API key. **Start Grok review from scratch** makes it ignore saved summaries.
- **Make eBook cover** and **Make paperback wrap cover**.
- **Social launch kit** — posts and graphics for social media, written to `output/social/`. It never posts anything.
- **Serial schedule** and **Serial exports** — see [[Serial]].
- **Backup now** — zips the project into `backups` (keeps the newest 20 by default).
- **Record revision** — takes a named snapshot. See [[History]].
- **Listing**, **Blurb**, **Synopsis**, **Series bible** (under **Grok drafts**) — files for you to read; they never change your book.

## Advance Reader Copy

**Build ARC** makes a copy with an "Advance Reader Copy — not for sale" page, optionally with the reviewer's name and a "not for sale" line under every chapter heading.

## One job at a time

While a job runs, the buttons wait so you do not start a second one by accident. A progress panel and the Output log show what is happening.

![The progress panel during a Grok review](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/job-progress.png)

## The file viewer

In any **Files the toolkit made** list, click a text file (`.md`, `.txt`, `.html`, `.json`, `.yaml`, `.csv`) to read it in the toolkit. Markdown is shown as formatted text. **Edit** opens it in the editor, and **Download** is still there. EPUB, PDF and Word files download.

![The file viewer](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/file-viewer.png)
