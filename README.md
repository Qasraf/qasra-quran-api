# QASRA Quran API

Read a verse in Arabic, compare translations, or look up a commentary. Send a GET request to [quran.qasra.org](https://quran.qasra.org/). The API returns JSON and works in a browser without an API key.

[Try a verse](https://quran.qasra.org/114/1?t=18,61) · [Choose a translation](translations.md) · [Choose a tafseer](tafseers.md) · [Browse all surahs](https://quran.qasra.org/surahs)

## Your first request

For Surah An-Nas, ayah 1, use `/114/1`. Add `?t=18,61` to read Wahiduddin Khan’s English and Urdu translations alongside the Arabic.

```sh
curl -fsS 'https://quran.qasra.org/114/1?t=18,61'
```

```json
{
  "surah": 114,
  "ayah": 1,
  "arabic": "قُلْ أَعُوذُ بِرَبِّ ٱلنَّاسِ",
  "translations": {
    "t18": "Say, \"I seek refuge in the Lord of people,",
    "t61": "کہو، میں پناہ مانگتا ہوں لوگوں کے رب کی"
  },
  "attribution": "QASRA Quran API",
  "organization": "Quran and Sunnah Research Academy Foundation"
}
```

For commentary on the same verse, append `&f=1`. [Open the combined response](https://quran.qasra.org/114/1?t=18,61&f=1) and look for `tafseer.f1`. It contains the text of *Tazkirul Quran*. The URL takes numbers. The JSON keys keep the letters so you can tell a translation from a commentary.

## Choose a passage

| Example | What you get |
| --- | --- |
| [`/2`](https://quran.qasra.org/2) | All of Al-Baqarah in Arabic |
| [`/2/255`](https://quran.qasra.org/2/255) | A single verse |
| [`/2/1-20?t=18`](https://quran.qasra.org/2/1-20?t=18) | Verses 1 through 20 with English translation |
| [`/114?f=1`](https://quran.qasra.org/114?f=1) | A full surah with commentary |
| [`/114/1?f=1,2`](https://quran.qasra.org/114/1?f=1,2) | Two commentaries on one verse |
| [`/2/1-20?t=18,61&f=1,2`](https://quran.qasra.org/2/1-20?t=18,61&f=1,2) | A passage with both translations and both commentaries |

Use one-based numbers. Ranges include both ends and stay within one surah. Each parameter accepts up to five comma-separated IDs. Pass each parameter once. Repeated IDs collapse into one key.

A single verse comes back as an object. A range or full surah returns `surah`, `from`, `to`, `count` and a `data` array in ayah order. Even a range like `/2/1-1` returns an array inside `data`. Both formats include the two credit fields at the top level.

Every verse includes Arabic. Omitted options leave out the corresponding fields. A requested entry with no text for that verse returns `null`. Treat the text as content and render it with `textContent` in a browser.

## Build a language picker

Fetch [`/catalog`](https://quran.qasra.org/catalog) once to populate both menus. Display the language and translator or book name. Store the numeric `id` for requests and use `code` to read the result.

| Directory | Contents |
| --- | --- |
| [`/surahs`](https://quran.qasra.org/surahs) | Names and verse counts for all 114 surahs |
| [`/translations`](https://quran.qasra.org/translations) | 62 entries with translator and language |
| [`/tafseers`](https://quran.qasra.org/tafseers) | 24 works with title, author and language |
| [`/translations?lang=ur`](https://quran.qasra.org/translations?lang=ur) | Urdu translations |
| [`/tafseers?lang=en`](https://quran.qasra.org/tafseers?lang=en) | English commentaries |
| [`/translations/18`](https://quran.qasra.org/translations/18) · [`/tafseers/1`](https://quran.qasra.org/tafseers/1) | One directory entry by ID |

### JavaScript

Run this in a browser console. It prints the first three verses with Urdu translation and English commentary.

```js
const response = await fetch("https://quran.qasra.org/2/1-3?t=61&f=1")
const result = await response.json()
if (!response.ok) throw new Error(result.error)
for (const verse of result.data) {
  console.log(verse.ayah, verse.arabic, verse.translations.t61, verse.tafseer.f1)
}
```

### Python

```python
import json
from urllib.request import urlopen

with urlopen("https://quran.qasra.org/2/255?t=18", timeout=20) as response:
    verse = json.load(response)
print(verse["arabic"])
print(verse["translations"]["t18"])
```

## Limits and errors

Use ranges for long commentaries. Cache responses for up to 24 hours. The public API allows approximately 120 requests per minute per IP at each edge location. People on a shared network may share that allowance.

| HTTP status | What to do |
| --- | --- |
| 400 | Check verse bounds, parameter names and IDs. |
| 404 | Check the path or directory entry. |
| 429 | Wait 60 seconds before retrying. |
| 503 | Retry later, preferably with a shorter passage. |

Read the JSON `error` field for details. If a passage looks wrong, [open an issue](https://github.com/Qasraf/qasra-quran-api/issues) with the request URL, verse number, source code and expected text. Please omit credentials and personal information.

When quoting a translation or commentary, credit its translator or author and check the work’s reuse terms.

**QASRA Quran API**
Quran and Sunnah Research Academy Foundation
