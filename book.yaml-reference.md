# book.yaml reference

Every book folder has a `book.yaml` file with the book's settings. You can change most of them on the [[Book Settings]] page without touching the file. This page lists every key.

## Which value wins

For each setting the toolkit uses, in this order:

1. **The book's own value** in `book.yaml`
2. **Your master default** from the master folder (`defaults.yaml`, `copyright.yaml`, `ai-usage.yaml`, `typography.yaml`) or the setup profile
3. **The built-in default**

A master default only fills in what the book does not set. **Saving settings in the app rewrites `book.yaml` and drops comments**; the old file is kept as `book.yaml.bak`.

Title, subtitle, description and version are different for every book, so they have no master default.

## Book details

| Key | What it is | Built-in default |
|---|---|---|
| `title` | Book title (required) | none |
| `subtitle` | Subtitle | empty |
| `author` | Author name (required, or taken from the master/profile) | master / profile |
| `language` | Language code, e.g. `en` | `en` |
| `identifier` | Unique id (ISBN or `urn:...`) | a stable id from title + author |
| `publisher` | Publisher | empty |
| `description` | Store description (KDP limit 4000 characters is checked) | empty |
| `subjects` | List of subjects/genres | none |
| `series` | Series name (used on generated covers) | empty |
| `number` | Number in the series (Library order) | none |
| `status` | Your status word for the Library (drafting, review, published...) | unset |
| `version` | Book version; turns on versioned file names, build numbers and a revision per build | none |
| `cover` | Cover image (`cover/cover.jpg`); PNG, CMYK or grey is converted to RGB JPEG | none |
| `cover_theme` | Look of a generated cover | `midnight` |
| `chapters_dir` | Folder with the chapters | `chapters` |
| `reference_dir` | Author-side notes folder | `reference` |
| `scene_break` | Scene-break mark | `* * *` |
| `output` | Where built files go | `output` |
| `store` | Store to check for: `kdp`, `apple`, `kobo`, `google`, `d2d`, `generic` | `kdp` |
| `profile` | `false` = do not inherit the setup profile | `true` |
| `master` | Path to a master folder, or `false` to opt out | found automatically |
| `extra_css` | CSS file added to the default stylesheet | none |

## Copyright, front and back matter

| Key | What it is | Built-in default |
|---|---|---|
| `copyright.year` | Copyright year | current year |
| `copyright.holder` | Copyright holder | master, else author |
| `copyright.license` | `all-rights-reserved`, `cc-by`, `cc-by-sa`, `cc-by-nc`, `cc-by-nc-nd`, `cc0`, `custom` | `all-rights-reserved` |
| `copyright.license_text` | Your exact wording (replaces the standard text) | empty |
| `copyright.lines` | Extra lines on the copyright page | none |
| `dedication` | Dedication text, or `front/dedication.md` | none |
| `epigraph` | `{quote: ..., attribution: ...}` or plain text | none |
| `foreword`, `preface`, `afterword`, `authors_note`, `acknowledgments` | Text, or `{file: ...}`, or `{page: name}` for a master page | none |
| `dramatis_personae` | List of `{name, description}`, or a file | none |
| `glossary` | List of `{term, definition}`, or a file | none |
| `parts` | `[{title: "Part One", before: 1}]` part dividers | none |
| `maps` | `[{image: ..., caption: ..., alt: ...}]` | none |
| `about_author` | About the author text, file or master page | master bio |
| `also_by` | List of `{title, description, url}`; this book is left out automatically | master list |
| `sneak_peek` | `{title: ..., file: ...}` or `text:` | none |
| `author_links` | `[{label, url}]`; `newsletter_url:` adds a link; duplicates kept once | master links |
| `quotes` | Praise quotes for the back cover and optional "Praise for" page | none |
| `tagline`, `blurb` | Back cover text | empty |
| `sections` | On/off per page, e.g. `sections: {dedication: false}` | on when there is content |
| `order` | Custom page order (must include `chapters`) | standard order |

See [[Front and Back Matter]].

## AI usage page

| Key | What it is |
|---|---|
| `ai_disclosure.level` | `human`, `assisted`, `cowritten`, `mostly_ai`, `fully_ai` |
| `ai_disclosure.uses` | e.g. `spellcheck`, `brainstorming`, `cover_art` |
| `ai_disclosure.contributions` | e.g. `concept`, `plot`, `drafting`, `approval` |
| `ai_disclosure.tools` | Tool names |
| `ai_disclosure.note` | Free text |

The page is only included with `sections: {ai_disclosure: true}`.

## Images, print and typography

| Key | What it is | Built-in default |
|---|---|---|
| `image_alts` | `{map.jpg: "Alt text"}` | none |
| `images` | `{optimize: true, max_width: 1600, max_height: 2560, quality: 85}` | as shown |
| `accessibility` | `hazards`, `summary`, `conforms_to`, `certified_by`; `false` leaves it out | automatic |
| `kdp.print` | `true` = `build` also writes the paperback PDF | `false` |
| `print` | `trim` (e.g. `6x9`), `paper`, `font_size`, `chapters_start_recto`, fonts | 6x9, white |
| `typography.theme` | `classic`, `modern`, `fantasy`, `thriller`, `minimal` | classic |
| `typography.body_font` / `heading_font` / `chapter_font` | Bundled font name, a path, or your own font files | theme's font |
| `typography.size` | EPUB body size (relative units) | `1em` |
| `typography.print_size` | Paperback size in points | 11 |
| `typography.line_height` | Line spacing | 1.5 |
| `typography.paragraph` | `indent` or `block` | `indent` |
| `typography.indent` | First-line indent | `1.2em` |
| `typography.first_no_indent` | No indent on the first paragraph | `true` |
| `typography.align` | `justify` or `left` | `justify` |
| `typography.hyphenate` | Hyphenation | `true` |
| `typography.respect_reader` | Do not set size or line height in the EPUB | `true` |
| `typography.chapter` | `{number: none/numeral/word/roman, show_title, ornament, sink}` | number none |
| `typography.drop_cap`, `typography.first_line_small_caps` | Drop cap, small caps | `false` |
| `typography.scene_break` | Scene-break mark, or `blank` | `* * *` |

## LitRPG boxes

| Key | What it is | Built-in default |
|---|---|---|
| `litrpg.box_style` | `box`, `double`, `console`, `plain` | `box` |
| `litrpg.royalroad_width` | Royal Road box width, percent | 80 |
| `litrpg.styles` | Saved looks, e.g. `ember: {frame: double, bg: "#6a2418"}` | none |
| `litrpg_tracker.volatile` | Stats that go up and down and are never warned about | hp, mp, xp, stamina, energy, sp, light remaining |
| `litrpg_tracker.currency` | Names treated as money | gold, silver, copper, coins, money, credits |

## Writing tools

| Key | What it is | Built-in default |
|---|---|---|
| `writing_checks.repeat_window` | Same word again within this many words (0 = off) | 25 |
| `writing_checks.repeat_phrase_window` | Same three-word phrase again within this many words | 150 |
| `writing_checks.repeat_min_letters` | Shortest word counted for repeats | 5 |
| `writing_checks.repeat_skip` | Extra words never counted as repeats | `[]` |
| `writing_checks.ly_per_1000` | -ly adverbs per 1,000 words | 10 |
| `writing_checks.filler_per_1000` | Filler uses per 1,000 words | 3 |
| `writing_checks.filler_words` | Filler list; `that=12` gives one word its own limit | just, really, very, ... that=12 |
| `writing_checks.long_sentence_words` | Long sentence length | 40 |
| `writing_checks.opener_run` | Sentences in a row with the same opener | 3 |
| `writing_checks.fancy_tag_percent` / `fancy_tag_min` | Fancy dialogue tags share and minimum count | 40 / 4 |
| `word_goals.daily` / `word_goals.weekly` | Writing goals in words | none |

## Serial, Grok, backups

| Key | What it is | Built-in default |
|---|---|---|
| `serial.platforms` | `{royalroad: {url: ..., tags: [...]}, ...}` | none |
| `serial.schedule` | `{days: [mon, wed, fri], time: "09:00", timezone: ..., start: 2026-12-07, per_release: 1}` | none |
| `serial.released` | Chapters already live | 0 |
| `serial.scheduled_on_site` | Chapters already scheduled on the site | 0 |
| `serial.buffer_warn` | Warn when fewer drafted chapters than this are left | 3 |
| `serial.default_pre_note` / `default_post_note` | Author notes before/after every chapter | empty |
| `serial.notes` | `{5: {post: "..."}}` notes for one chapter | none |
| `grok.model` | Grok model | `grok-4.7` |
| `grok.timeout` | Seconds to wait for Grok (or `XAI_TIMEOUT`) | 600 |
| `grok.continuity_model` | Model for the continuity step only | same as `grok.model` |
| `review.checks` | Which review checks run (`repeats`, `phrases`, `aiisms`, `timeline`, `plot`) | local checks on |
| `review.ai_phrases_file` | Your own list of AI-ish phrases | none |
| `backup.keep` | Backups to keep | 20 |
| `revisions.auto` | Record a revision on every build even without `version` | `false` |
| `arc` | `{release_date, notice, watermark}` for Advance Reader Copies | none |

## Example

See the [invented sample book.yaml](https://github.com/SeriousYes/seriousbooks-toolkit/blob/v0.15.0/examples/sample-book/book.yaml).
