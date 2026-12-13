# Troubleshooting / FAQ

**Windows would not run the installer.** If Windows warns that the file came from the internet, click **More info**, then **Run anyway**. You can open `Install-SeriousBooks.bat` in Notepad first and read it.

**I set `XAI_API_KEY` but the toolkit still says it is not set.** Quit the app completely (**Quit**, then close the tab). Open it again from the Start menu or Desktop shortcut. An app that was already running cannot see a key added after it started.

**A button seems stuck, or two things will not run at once.** Only one job runs at a time. Watch the progress panel and the Output log. When the job finishes, the buttons work again.

**A Grok review or draft sits on "Asking Grok..." for a long time.** That can be normal on a long book. Watch the progress panel and the "Still waiting on Grok..." lines in the log. Chapter summaries are saved, so running the review again is usually faster.

**The cover check warns that the cover is too short.** KDP's ideal is 1600×2560. Use **Fix this** on the Dashboard or the Cover page to make a taller copy. The original stays in the folder. Rebuild the EPUB after **Use this cover**.

**I closed the browser tab and thought the app was still running.** Closing the last tab stops the app after a few seconds (or after a running job finishes). You can also click **Quit**. Opening the app again while it is running brings back the existing window.

**I cannot find my book.** Look in `C:\Users\YourName\seriousbooks`, or in the folder you chose in Projects. Each book is a folder with `book.yaml` and a `chapters` folder. The `_master` folder is your shared author info, not a book.

**My comments in `book.yaml` disappeared.** Saving settings in the app rewrites `book.yaml` and does not keep comments. The previous file is kept as `book.yaml.bak`.

**A setting is not what I expected.** Look at the small line under the field in Book settings: it says whether the value comes from the book, the master default or the built-in default. See [[book.yaml reference]].

**The Codex shows a name that is not a name, or two entries for one person.** Click it and use **This isn't a name**, **Count together with...** or **Edit this entry**. Corrections are saved in `codex.yaml`.

**Uninstall: are my books deleted?** No. Uninstall removes the program and its shortcuts only. Your books and the `_master` folder stay.

**I need to send a bug report.** Use **About > Copy log for support**, and say what you clicked and what you expected. Please do not send unpublished manuscript text, API keys or personal data. See [[Contact]]. Just want to say hi, ask a question or share an idea? Try the [Discussions](https://github.com/SeriousYes/seriousbooks-toolkit/discussions), or chat on [Discord (SeriousServer)](https://discord.gg/JqnUaGYPZG).

**I use a Mac or Linux.** See [[Install and Update]].
