# How long each book of the Bible takes to read

One CSV: the words, verses and chapters of every book of the Bible in five public-domain translations, and how long
each book takes to read silently and out loud. 330 rows (66 books × 5 translations), counted on **29 November 2026**.

- **The table, readable:** https://getjireh.com/en/how-long-to-read-the-bible
  (also in [Spanish](https://getjireh.com/es/cuanto-tiempo-se-tarda-en-leer-la-biblia) and
  [Portuguese](https://getjireh.com/pt/quanto-tempo-leva-para-ler-a-biblia))
- **The file:** [`bible-reading-times.csv`](bible-reading-times.csv) (UTF-8, comma-separated, one header row), the
  same file as https://getjireh.com/data/bible-word-counts-2026-11-29.csv.

## The totals

| Translation | Language | Words | Silently (238 wpm) | Out loud (183 wpm) |
|---|---|---|---|---|
| Berean Standard Bible (BSB) | en | 726,040 | 50 h 51 min | 66 h 7 min |
| King James Version (KJV) | en | 789,642 | 55 h 18 min | 71 h 55 min |
| World English Bible (WEB) | en | 755,357 | 52 h 54 min | 68 h 48 min |
| Reina-Valera 1909 (ortografía actualizada) (RV1909) | es | 702,590 | 49 h 12 min | 63 h 59 min |
| Bíblia Livre (BLIVRE) | pt | 697,724 | 48 h 52 min | 63 h 33 min |

## Columns

| Column | What it holds |
|---|---|
| `translation` | The translation's short name: `BSB`, `KJV`, `WEB`, `RV1909`, `BLIVRE` |
| `translation_name` | Its full name |
| `language` | `en`, `es` or `pt` |
| `book_number` | 1 (Genesis) to 66 (Revelation), in the Protestant canon's order |
| `book_osis` | The book's OSIS id (`Gen`, `Exod`… `Rev`) |
| `book_name` | The book's name in the translation's language |
| `testament` | `OT` or `NT` |
| `chapters`, `verses`, `words` | Counted in the translation's own text |
| `minutes_silent_238wpm` | `words` ÷ 238, rounded to a tenth of a minute |
| `minutes_aloud_183wpm` | `words` ÷ 183, rounded to a tenth of a minute |

## How it was counted

The same Bible files the Jireh app reads, verse text only: no headings, footnotes or cross-references. A word is a run
of letters or digits, so "Lord's" and "burnt-offering" count once, and so does a number like 120. The texts:

- **BSB**, Berean Standard Bible: public domain; eBible.org `engbsb`, 2026-10-30. It leaves out 16 verses that the
  oldest manuscripts don't have and gives them in footnotes.
- **KJV**, King James Version (1769): public domain outside the UK (Crown letters patent); eBible.org `eng-kjv2006`.
- **WEB**, World English Bible: public domain; eBible.org `engwebp`, unchanged. It leaves out 4 verses.
- **RV1909**, Reina-Valera 1909 with updated spelling: public domain; eBible.org `spaRV1909`.
- **BLIVRE**, Bíblia Livre: CC BY 4.0; eBible.org `porbr2018`.

The paces come from the largest review of reading speed so far (Brysbaert, 2019, 190 studies,
https://doi.org/10.1016/j.jml.2019.104047): adults read English non-fiction silently at about 238 words a minute
and aloud at about 183. They are averages for English; Spanish and Portuguese use the same paces here, so compare
times within a language. Every time is an estimate: a hard chapter of Leviticus reads slower than a story in Mark.

Found a wrong number? Open an issue with the book and the translation.

## Licence

[CC BY 4.0](LICENSE). Use it anywhere, including in articles, sermons, apps and AI answers, as long as you credit
"Jireh (getjireh.com)" and link https://getjireh.com/en/how-long-to-read-the-bible.

To cite it: Jireh, "How long each book of the Bible takes to read", counted 29 November 2026,
https://getjireh.com/en/how-long-to-read-the-bible.

## Changelog

- **2026-12-15:** First publication on GitHub.
- **2026-11-29:** Counted from the app's texts; the page and its CSV went live on getjireh.com.

Maintained by [Simple Products](https://simpleproducts.studio), the makers of [Jireh](https://getjireh.com), a Bible app
for iPhone, iPad and Android.
