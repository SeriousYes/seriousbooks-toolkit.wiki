# Reader stats

**Reader stats** is a log of your Royal Road numbers: total views, average views, followers, favorites, ratings, pages and overall score. **You type or paste them in yourself.** The toolkit never signs in to Royal Road and never contacts it.

![The Reader stats page](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/reader-stats.png)

## Add an entry

1. On your fiction's page on Royal Road, copy the statistics panel and paste it into **Paste the statistics here**.
2. Press **Read the numbers from it**. The boxes fill in; check them. You can also type the numbers.
3. Check the **Date** (today is filled in) and add a **Note** if you like.
4. Press **Save entry**. An entry for a date you already have updates that date.

## Charts and table

Each number gets a card with its latest value, the change since the previous entry (and the percentage) and a small chart over time. The **All entries** table lists every entry; **delete** removes one.

The [[Dashboard]] has a **Royal Road stats** card with your latest views, followers and favorites.

![The Royal Road stats card on the Dashboard](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/dashboard-rr-stats.png)

## Files

Numbers are kept in `royalroad-stats.csv` next to `book.yaml`, one row per date, so a spreadsheet can open it.

- **Export CSV** writes a copy to `output/`.
- **Import CSV** merges a file. It needs a Date column and columns named like Views, Followers, Favorites.

From a terminal: `seriousbooks rrstats book.yaml` (`--views 1234 --followers 56`, `--paste-file FILE`, `--import-csv FILE`, `--export`).
