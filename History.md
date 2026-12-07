# History

**History** lets you look back at earlier versions of the book, compare two points, or restore a file.

![The History page with a revision table and a rendered diff](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/history-table-diff.png)

## The revision table

The page opens with a table of revisions, newest first: date, version, build, words, word-count change (green when you added words, red when you removed some), message and Git commit.

- Click a column heading to sort.
- **Compare with now** on a row shows what changed between that revision and your current files.

## Compare

In **Compare**, type the revisions to compare (**From revision** and **To**; `working` means your current files) and press **Show diff**. You get a table of the files that differ, then each chapter's text with removed words struck through in red and added words highlighted in green. **Line diff** shows the plain line-by-line diff.

## Restore

Type a revision (and optionally one file) and press **Restore**. A safety snapshot is taken first, so you can undo a restore with another restore.

## Snapshots and backups

- A revision is recorded when you build (if the book has a `version`) and when you press **Record revision** on [[Build & tools]].
- **Backup now** on Build & tools zips the project (not `output`, old backups or secrets) into `backups`.

From a terminal: `seriousbooks history book.yaml`, `seriousbooks diff r1 r2`, `seriousbooks restore r1`.
