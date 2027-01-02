# LearnAndPlay

Small games to help children to learn foreign languages.

Published on https://nesterovsky-bros.github.io/LearnAndPlay/word-trainer.html
(see old version on https://learn-and-play.nesterovsky-arthur.workers.dev/word-trainer)

## Word trainer

`word-trainer.html` quizzes English words in five modes: translation from the native language, translation to it, spelling, pronunciation (with record-and-replay), and memory (a 4×4 board of English words and their translations to match).

### Interface

- Language buttons (left) switch the translation language. They are built from the translation columns in the word list.
- The first column of the word list is the language being learned (English by default). Its name is shown in the mode tabs, and words are spoken in a matching voice (English, French, Italian, German, Arabic, Chinese, Japanese, Spanish, Portuguese). Arabic and Hebrew text is displayed right-to-left automatically.

Ready-made lists, each with the same 73 words translated to Russian and Hebrew: [word-list-en.csv](word-list-en.csv) (English, the built-in default), [word-list-fr.csv](word-list-fr.csv) (French), [word-list-it.csv](word-list-it.csv) (Italian), [word-list-de.csv](word-list-de.csv) (German), [word-list-ar.csv](word-list-ar.csv) (Arabic), [word-list-zh.csv](word-list-zh.csv) (Chinese), [word-list-ja.csv](word-list-ja.csv) (Japanese), [word-list-es.csv](word-list-es.csv) (Spanish), [word-list-pt.csv](word-list-pt.csv) (Portuguese).
- The "Upload words ▾" button (right) expands or collapses the upload panel.
- In the panel, choose a JSON or CSV/TSV file to replace the word list, or press "Restore built-in list" to go back to the default words.

The uploaded list is stored in the browser's `localStorage`, so it persists between visits on the same browser.

### Supported languages

- **Interface languages:** Русский, עברית, and English (the page title, tabs, and hints).
- **Learned languages** (first column of the word list), with built-in names and speech voices: `en` English, `fr` French, `it` Italian, `de` German, `ar` Arabic, `zh` Chinese, `ja` Japanese, `es` Spanish, `pt` Portuguese.
- **Translation languages** (other columns): any code. Each one gets a language button. The interface names a language by its code only if it has no built-in name.

Speech uses the browser's voices, which come from the operating system. If no voice exists for the learned language, the page shows a warning instead of speaking. To add a voice on Windows, install the language's speech feature in Settings → Time & language → Language & region.

### Changing the default learning language

The built-in list (`DEFAULT_WORDS` in [word-trainer.html](word-trainer.html)) is English. Its first key is the learned language. To make the built-in list another language, replace `DEFAULT_WORDS` with a list whose first key is that language's code, for example `{ "fr": "Cuisine", "ru": "Кухня", "he": "מטבח" }`.

Without editing code, upload one of the ready-made CSV files above. The upload is saved in the browser, so it stays the default for that browser until you press "Restore built-in list", which returns to `DEFAULT_WORDS`.

### Word list format

The first field (column) is the language being learned. Every remaining field is a translation, and the interface offers a button per translation language. Each row must have a non-empty value for every field.

**JSON** — an array of objects. Keys are language codes (for example `en`, `he`, `ru`; or `fr`, `ru`, `he` for French):

```json
[
  { "en": "Kitchen", "he": "מטבח", "ru": "Кухня" },
  { "en": "Street", "he": "רחוב", "ru": "Улица" }
]
```

**CSV / TSV** — the first row is a header with the learned-language column first, then the translation columns. Values may be quoted with `"` (for quotes or commas inside a value, double them as `""`). The delimiter (comma, semicolon, or tab) is detected automatically:

```csv
en,he,ru
Kitchen,מטבח,Кухня
"Good, morning",בוקר טוב,"Доброе утро"
```

Header names must be unique and non-empty, and every row must have the same number of columns as the header.

For example, a French list for Russian and Hebrew speakers:

```csv
fr,ru,he
bonjour,Здравствуйте,שלום
chat,Кошка,חתול
```

