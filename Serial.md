# Serial

**Serial** prepares chapters for web-serial sites such as Royal Road and Scribble Hub. The toolkit never posts for you: you copy a chapter and paste it into the site's own editor, and you use the site's own scheduler.

![The Serial page set to Royal Road](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/serial.png)

1. Pick a **Platform** at the top. The help line changes with the site.
2. For each chapter use **Copy chapter**, then paste it into the site.
   - **Royal Road** and other HTML sites: **Copy chapter** puts clean HTML on the clipboard. If paragraph spacing looks wrong, try the editor's "clean paste" option.
   - **Scribble Hub** and other plain-text sites: you get plain text, because their editor has no HTML mode.
3. **Copy title** and **Copy author note** copy those separately.

## Preview

On Royal Road and other HTML sites each chapter has a **Preview** button. It shows the chapter the way the site is likely to show it after its cleaner runs, in light or dark theme and at phone width. **What Royal Road would change** lists anything the site removes or changes. It is an approximation; always check with the site's own Preview before publishing.

![The Royal Road preview in the light theme](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/rr-preview-light.png)

Under the preview, **Save a box as a picture** saves a LitRPG box or story block as a PNG in `output/pictures/`. See [[LitRPG Boxes and Story Blocks]].

## Schedule and export

- **Generate schedule and calendar** plans release dates from the `serial:` settings in `book.yaml` and writes `output/serial/schedule.md` and a calendar file (`.ics`). The schedule is shown on the page as a formatted table.
- **Export** writes paste-ready files for the chosen platform into `output`.

For Royal Road details see [[Royal Road Publishing]]. For reader numbers see [[Reader stats]].
