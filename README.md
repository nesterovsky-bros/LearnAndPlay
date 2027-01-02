# LearnAndPlay

Small games to help children to learn foreign languages.

Published on https://dash.cloudflare.com:
See https://learn-and-play.nesterovsky-arthur.workers.dev/word-trainer

## Word trainer

`word-trainer.html` quizzes English words in five modes: translation from the native language, translation to it, spelling, pronunciation (with record-and-replay), and memory (a 4×4 board of English words and their translations to match).

### Interface

- Language buttons (left) switch the translation language. They are built from the languages present in the word list; English is always the word being learned.
- The "Upload words ▾" button (right) expands or collapses the upload panel.
- In the panel, choose a JSON or CSV/TSV file to replace the word list, or press "Restore built-in list" to go back to the default words.

The uploaded list is stored in the browser's `localStorage`, so it persists between visits on the same browser.

### Word list format

Each word needs an `en` value and at least one translation column. Every row must have a non-empty value for every column.

**JSON** — an array of objects. Language codes are free-form keys (for example `he`, `ru`, `es`):

```json
[
  { "en": "Kitchen", "he": "מטבח", "ru": "Кухня" },
  { "en": "Street", "he": "רחוב", "ru": "Улица" }
]
```

**CSV / TSV** — the first row is a header with `en` and the translation columns. Values may be quoted with `"` (for quotes or commas inside a value, double them as `""`). The delimiter (comma, semicolon, or tab) is detected automatically:

```csv
en,he,ru
Kitchen,מטבח,Кухня
"Good, morning",בוקר טוב,"Доброе утро"
```

Header names must be unique and non-empty, and every row must have the same number of columns as the header.

