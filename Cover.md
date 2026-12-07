# Cover

**Cover** shows the ebook front cover and the paperback wrap, with size, DPI and a plain-language KDP check.

![The Cover page](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/cover.png)

- **Ebook front cover** — **Use chosen file** picks an image; **Open folder** opens the cover folder.
- **Paperback wrap** — the full wrap (back, spine and front). **Rebuild wrap** makes it again after changes.
- **Generate cover** — makes a typographic cover from the title, author and series, with no API key. Optional Grok art can make a background (billed by xAI; see [[Grok Features]]).

## Cover too short for KDP?

KDP's ideal ebook cover is 1600 pixels wide by 2560 pixels tall. If yours is shorter, the check says so and a **Fix this** button appears on the [[Dashboard]] and here.

![The Adjust cover for KDP dialog](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/cover-fix.png)

**Fix this** makes a new 1600×2560 JPEG. The art is fitted to the width and centred on a blurred, slightly darkened background. Your original file is never overwritten. Look at the before-and-after, press **Use this cover**, then rebuild the EPUB so the new cover is in the file you upload.
