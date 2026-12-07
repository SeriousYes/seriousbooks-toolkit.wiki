# Royal Road Publishing

The toolkit helps you prepare chapters for Royal Road. It **never posts for you, never signs in and never scrapes** the site. You paste the chapter into Royal Road's own editor and use its own scheduler.

## Prepare a chapter

1. Open **Serial** in the sidebar and pick **Royal Road** as the platform.
2. Press **Copy chapter** next to a chapter. Clean HTML goes to your clipboard.
3. In Royal Road's chapter editor, switch to the HTML editor and paste. If paragraph spacing looks wrong, try the editor's "clean paste" option.
4. **Copy title** and **Copy author note** copy those separately.

![The Serial page set to Royal Road](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/serial.png)

## Preview on Royal Road

Press **Preview on Royal Road** on a chapter. It shows the same HTML after Royal Road's cleaner is likely to have run.

![The Royal Road preview in the light theme](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/rr-preview-light.png)

- **Light theme** / **Dark theme** switch the page. **Phone width** shows a narrow page.
- **What Royal Road would change** lists things the site removes (classes, ids, some CSS, scripts), things it overrides (table borders) and things worth checking (pure white or black text, low contrast, wide tables).

![What Royal Road would remove from a hand-made HTML box](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/rr-preview-flags.png)

This is an approximation built from Royal Road's guides and author reports. Before you publish, paste the chapter into a draft on Royal Road and use its own Preview.

## LitRPG boxes on Royal Road

Royal Road removes classes and most CSS, but keeps inline background and text colours. The toolkit's boxes use mid-tone backgrounds with soft off-white text, readable in both Royal Road themes. See [[LitRPG Boxes and Story Blocks]].

## Schedule

**Generate schedule and calendar** writes a release plan from the `serial:` settings in `book.yaml`:

```yaml
serial:
  platforms: { royalroad: {url: "https://www.royalroad.com/fiction/00000/marrow-bay", tags: [mystery] } }
  schedule: { days: [mon, wed, fri], time: "09:00", timezone: America/Phoenix, start: 2026-12-07, per_release: 1 }
  released: 0
  scheduled_on_site: 0
  buffer_warn: 3
  default_post_note: "Thanks for reading!"
```

It writes `output/serial/schedule.md` (with a checklist) and `schedule.ics` (calendar). **Export** writes paste-ready chapter files into `output`.

Author notes for one chapter can also live in `notes/<chapter-file-name>.pre.md` or `.post.md` in the book folder.

## Reader numbers

Keep a log of views, followers and favorites on the [[Reader stats]] page. You type or paste them in.
