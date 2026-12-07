# Goals

Writing goals and streaks are a card on the [[Dashboard]] called **Writing goals**.

![The Writing goals card on the Dashboard](https://raw.githubusercontent.com/SeriousYes/seriousbooks-toolkit/v0.15.0/docs/images/goals-dashboard.png)

## Set a goal

Open **Change goals** in the card and type a daily goal, a weekly goal, or both (in words).

- **Save for this book** writes `word_goals: {daily: ..., weekly: ...}` to `book.yaml`.
- **Save as master default** makes it the default for every book.

The order is: the book's own goal, then the master default, then none. A week starts on Monday.

## What the card shows

- How much you have written today and this week, and how far you are from each goal.
- Your **streak**: days in a row that met the daily goal. If today is not finished yet, the streak still counts up to yesterday, so it does not drop to zero in the morning. Without a daily goal there is no streak.
- A small chart of new words per day for the last four weeks. Darker bars are days that met the goal; the dashed line is the daily goal.

## How "words written" is counted

The toolkit notes your total chapter word count when the Dashboard opens, after a build, and when you save a chapter in the editor. The words written on a day are how much that total grew since the last note on an earlier day. Deleting text never counts as negative. Words typed in another program are counted the next time one of those moments happens. The notes are kept in `wordlog.json` next to `book.yaml`; saved revisions ([[History]]) also count.

From a terminal: `seriousbooks goals book.yaml --daily 1000 --weekly 5000` (0 removes a goal).
