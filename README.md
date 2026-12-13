<div align="center">

# QASRA Quran API

**Quran and Sunnah Research Academy Foundation**

[114 surahs](surahs.md) · 6,236 ayahs · [62 translations](translations.md) · [24 tafseer works](tafseers.md)

[**Open your first verse**](https://quran.qasra.org/112/1) · [Compare translations](https://quran.qasra.org/112/1?t=18,61) · [Read with tafseer](https://quran.qasra.org/112/1?t=18,61&f=1)

</div>

---

## Start here

Open [quran.qasra.org/112/1](https://quran.qasra.org/112/1) in your browser. You’ll see the first ayah of Surah Al-Ikhlas.

> قُلْ هُوَ ٱللَّهُ أَحَدٌ

The number **112** chooses the surah (chapter). The **1** after it chooses the ayah (verse). Change the last number to [2](https://quran.qasra.org/112/2) to read the next verse, or remove it to read [the whole surah](https://quran.qasra.org/112).

The API is free to use. You can try every example here without an account, an API key or any software beyond your browser. The browser shows JSON, a format that pairs labels with values. Look for `arabic` to find the verse.

**What would you like to do?**

| I want to… | Start with |
| --- | --- |
| Find a chapter by name | [Surah index with Arabic names and verse counts](surahs.md) |
| Read in my language | [Choose a translation](#choose-a-translation) |
| Understand a passage in more detail | [Add tafseer](#add-tafseer) |
| Read Arabic, translations and commentary together | [Combine everything in one link](#combine-everything-in-one-link) |
| Read several verses at once | [Request a range](#request-a-range) |
| Find a translator or a book by name | [Look up a code](#look-up-a-code) |
| Build a Quran reader | [Developer examples](#developer-examples) |
| Fix a link that doesn’t work | [Troubleshooting](#troubleshooting) |

## Choose a translation

Imagine you want to share the same verse with someone who reads English and someone who reads Urdu. You can send them one link.

[**Open 112:1 in Arabic, English and Urdu**](https://quran.qasra.org/112/1?t=18,61)

~~~text
https://quran.qasra.org/112/1?t=18,61
~~~

The letter **t** means translation. Here, `18` selects Wahiduddin Khan’s English translation and `61` selects his Urdu translation. A comma lets you ask for both.

| Reading preference | Try it |
| --- | --- |
| English | [/112/1?t=18](https://quran.qasra.org/112/1?t=18) |
| Urdu | [/112/1?t=61](https://quran.qasra.org/112/1?t=61) |
| Hindi | [/112/1?t=60](https://quran.qasra.org/112/1?t=60) |
| Bengali | [/112/1?t=1](https://quran.qasra.org/112/1?t=1) |
| Two English translations side by side | [/112/1?t=3,18](https://quran.qasra.org/112/1?t=3,18) |
| All four verses in English and Urdu | [/112?t=18,61](https://quran.qasra.org/112?t=18,61) |

### Reading the answer

~~~json
{
  "surah": 112,
  "ayah": 1,
  "arabic": "قُلْ هُوَ ٱللَّهُ أَحَدٌ",
  "translations": {
    "t18": "Say, \"He is God, the One,",
    "t61": "کہو، وہ اللہ ایک ہے"
  },
  "attribution": "QASRA Quran API",
  "organization": "Quran and Sunnah Research Academy Foundation"
}
~~~

The Arabic stays in `arabic`. Under `translations`, the labels `t18` and `t61` tell you which text belongs to each translator. The backslash before a quotation mark is how JSON represents a quote inside a sentence. A JSON reader displays the quotation mark itself.

Some translations carry a sentence across verse boundaries. [Read all four verses together](https://quran.qasra.org/112?t=18) to follow the English sentence beyond the comma.

[Browse all translations by language →](translations.md)

## Add tafseer

A translation gives the meaning of a verse in another language. A tafseer is a commentary that explains the passage. You can choose the book separately from the translation.

Use **f** for tafseer. For example, [112/1?f=1](https://quran.qasra.org/112/1?f=1) gives you the Arabic and Maulana Wahiduddin Khan’s *Tazkirul Quran*. Find the commentary under `tafseer` → `f1`.

| Commentary | Language | Try it |
| --- | --- | --- |
| Tazkirul Quran | English | [?f=1](https://quran.qasra.org/112/1?f=1) |
| Tafsir Ibn Kathir | Urdu | [?f=2](https://quran.qasra.org/112/1?f=2) |
| Tafsir Ibn Kathir | English | [?f=4](https://quran.qasra.org/112/1?f=4) |
| Tafsir Ibn Kathir | Bengali | [?f=7](https://quran.qasra.org/112/1?f=7) |
| Tafsir Azizul Haque Umari | Hindi | [?f=20](https://quran.qasra.org/112/1?f=20) |

Notice that Ibn Kathir has different numbers for different languages. To compare the Urdu and English editions, open [112/1?f=2,4](https://quran.qasra.org/112/1?f=2,4). Each edition has its own key in the response.

[Browse all commentary books and authors →](tafseers.md)

## Combine everything in one link

[**Read 112:1 with English, Urdu and Tazkirul Quran**](https://quran.qasra.org/112/1?t=18,61&f=1)

~~~text
https://quran.qasra.org/112/1?t=18,61&f=1
~~~

| Part of the link | What it does |
| --- | --- |
| `https://quran.qasra.org` | Sends your request to QASRA |
| `/112/1` | Picks Surah 112, ayah 1 |
| `?` | Starts the options |
| `t=18,61` | Includes two translations |
| `&` | Joins the next option |
| `f=1` | Adds one commentary |

<details>
<summary><strong>See the full JSON for this example</strong></summary>

~~~json
{
  "surah": 112,
  "ayah": 1,
  "arabic": "قُلْ هُوَ ٱللَّهُ أَحَدٌ",
  "translations": {
    "t18": "Say, \"He is God, the One,",
    "t61": "کہو، وہ اللہ ایک ہے"
  },
  "tafseer": {
    "f1": "The subject of the chapter is monotheism, or the oneness of God. The concept of God has been presented here in its purest form, ridding it of all polluting associations which people of every age have brought to it. There is no plurality of gods. There is only one God. All are dependent upon Him, but He is not dependent on anybody. He Himself has power over everything. He is far above being the progeny of anybody or having any offspring. He is such a unique Being that there is nobody like Him or equal to Him in any manner whatsoever. This is an early Makkan chapter. The doctrine of God’s pure unity, or the Divine oneness, is clearly stated here: God is not many, He is only one. Everyone is in need of Him, but He is not in need of anyone. He reigns over all things of the heavens and the earth. Unlike human beings, He has no son or father. He is eternal, without beginning or end, and is thus a Unique Being who has no equal. This chapter has been called the essence of the Quran. The Prophet Muhammad once described this chapter as ‘equivalent to one-third of the whole of the Quran.’ (Bukhari, Muslim)"
  },
  "attribution": "QASRA Quran API",
  "organization": "Quran and Sunnah Research Academy Foundation"
}
~~~

</details>

### Links you can share

| Passage | Included with the Arabic |
| --- | --- |
| [Al-Fatihah](https://quran.qasra.org/1?t=61&f=2) | Urdu translation and Urdu Tafsir Ibn Kathir |
| [Ayat al-Kursi, 2:255](https://quran.qasra.org/2/255?t=18&f=1) | English translation and Tazkirul Quran |
| [Al-Baqarah, 2:1–5](https://quran.qasra.org/2/1-5?t=60&f=20) | Hindi translation and commentary |
| [An-Nas](https://quran.qasra.org/114?t=1&f=7) | Bengali translation and commentary |

## Request a range

Put a hyphen between the first and last ayah numbers. Both ends are included. For example, [112/1-2](https://quran.qasra.org/112/1-2) returns exactly two verses.

~~~json
{
  "surah": 112,
  "from": 1,
  "to": 2,
  "count": 2,
  "data": [
    {
      "surah": 112,
      "ayah": 1,
      "arabic": "قُلْ هُوَ ٱللَّهُ أَحَدٌ"
    },
    {
      "surah": 112,
      "ayah": 2,
      "arabic": "ٱللَّهُ ٱلصَّمَدُ"
    }
  ],
  "attribution": "QASRA Quran API",
  "organization": "Quran and Sunnah Research Academy Foundation"
}
~~~

Each item inside `data` is one verse. The first item is ayah 1 and the second is ayah 2. The `count` tells you how many verses came back.

### Reading 20 ayahs at a time

Start with [2/1-20?t=18,61&f=1](https://quran.qasra.org/2/1-20?t=18,61&f=1). For the next page, change only the range to [2/21-40?t=18,61&f=1](https://quran.qasra.org/2/21-40?t=18,61&f=1).

Al-Baqarah has 286 ayahs. Its last page starts at 281, so ask for [2/281-286](https://quran.qasra.org/2/281-286). A request ending at 300 would go past the end of the surah. Start a new link for the next surah.

## Look up a code

Suppose you know the translator’s name but don’t remember the number. Open the [translation index](translations.md) and use **Ctrl+F** or **⌘F** to find the name. Check the language, then click the code to try it on verse 2:255. The [tafseer index](tafseers.md) works the same way.

| To find… | Open |
| --- | --- |
| Surah names and verse counts | [/surahs](https://quran.qasra.org/surahs) |
| All translators and editions | [/translations](https://quran.qasra.org/translations) |
| Only Urdu translations | [/translations?lang=ur](https://quran.qasra.org/translations?lang=ur) |
| All commentary books | [/tafseers](https://quran.qasra.org/tafseers) |
| Only English commentary books | [/tafseers?lang=en](https://quran.qasra.org/tafseers?lang=en) |
| Both directories in one request | [/catalog](https://quran.qasra.org/catalog) |

### What does a directory entry mean?

[Translation 18](https://quran.qasra.org/translations/18)

~~~json
{
  "id": 18,
  "code": "t18",
  "language": "English",
  "language_code": "en",
  "translator": "Wahiduddin Khan",
  "attribution": "QASRA Quran API",
  "organization": "Quran and Sunnah Research Academy Foundation"
}
~~~

[Tafseer 1](https://quran.qasra.org/tafseers/1)

~~~json
{
  "id": 1,
  "code": "f1",
  "name": "Tazkirul Quran",
  "author": "Maulana Wahiduddin Khan",
  "language": "English",
  "language_code": "en",
  "attribution": "QASRA Quran API",
  "organization": "Quran and Sunnah Research Academy Foundation"
}
~~~

Use the **id** in a link and the **code** to find the text in the answer. For example, send `?t=18` and read `translations.t18`. Use `language_code` to filter a directory. Several authors can share a language, so choose an edition before requesting a verse.

## Developer examples

The base URL is [https://quran.qasra.org](https://quran.qasra.org/). Send an HTTP GET with no request body. Responses use UTF-8 JSON. Browser requests from other origins are supported.

### cURL

Quote the URL so your shell passes the ampersand to the API.

~~~sh
curl -fsS 'https://quran.qasra.org/112/1?t=18,61&f=1'
~~~

### JavaScript · build a translation picker

Save this as `reader.html` and open it in a browser. Select a translator to read the first verse of Al-Ikhlas. The menu uses the live directory, so adding a translation to the API doesn’t require changing the list in your app.

~~~html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Read Al-Ikhlas</title>
<label>Translation <select id="edition" disabled></select></label>
<p id="arabic" lang="ar" dir="rtl"></p>
<p id="meaning" dir="auto" role="status">Loading…</p>
<script type="module">
  const menu = document.querySelector("#edition")
  const meaning = document.querySelector("#meaning")
  async function get(path) {
    const response = await fetch("https://quran.qasra.org" + path)
    const body = await response.json()
    if (!response.ok) throw new Error(body.error)
    return body
  }
  async function read() {
    menu.disabled = true
    try {
      const verse = await get("/112/1?t=" + menu.value)
      document.querySelector("#arabic").textContent = verse.arabic
      meaning.textContent = verse.translations["t" + menu.value] ?? "Text unavailable"
    } catch (error) {
      meaning.textContent = error.message
    } finally {
      menu.disabled = false
    }
  }
  try {
    const { translations } = await get("/catalog")
    for (const item of translations) {
      menu.add(new Option(item.language + " · " + item.translator, item.id))
    }
    menu.value = "18"
    menu.onchange = read
    await read()
  } catch (error) {
    meaning.textContent = error.message
  }
</script>
</html>
~~~

### Python · read a passage

This example uses Python’s standard library. It prints the first three verses of Al-Baqarah in order with Urdu translations.

~~~python
import json
from urllib.request import urlopen

url = "https://quran.qasra.org/2/1-3?t=61"
with urlopen(url, timeout=20) as response:
    passage = json.load(response)

for verse in passage["data"]:
    print(verse["ayah"], verse["arabic"])
    print(verse["translations"]["t61"] or "Text unavailable")
~~~

### Response reference

| Path | Where to find the result |
| --- | --- |
| `/{surah}/{ayah}` | Read `arabic`, `translations` and `tafseer` directly on the object. |
| `/{surah}` or `/{surah}/{first}-{last}` | Read the ordered `data` array. The outer object gives `surah`, `from`, `to` and `count`. |
| `/surahs` | Each entry in `surahs` has `id`, `name`, `arabic` and `ayahs`. |
| `/catalog` | Read the `translations` and `tafseers` arrays. |
| `/translations/{id}` or `/tafseers/{id}` | Read one directory entry directly. |

- Passage numbers start at 1. Even a one-verse range like `/112/1-1` returns a `data` array.
- Each verse includes Arabic. If you omit `t` or `f`, the matching field is absent. A requested edition with no text for that verse returns `null` under its code.
- The directory uses plural `tafseers`. A verse uses singular `tafseer`.
- Each response includes `attribution` and `organization` once at the top level.
- For long commentaries, request a few verses at a time. Render returned strings as text with `textContent`. Use `dir="auto"` for multilingual paragraphs.

### Limits and caching

Request up to five translation IDs and five tafseer IDs at once. List each option once and separate its IDs with commas. Duplicate IDs produce one result per code.

The public service allows approximately 120 requests per minute per IP at each edge location. People on the same network may share that allowance. Cache successful responses for up to 24 hours. For a reader app, load the directories once and reuse them as the reader moves between verses.

## Troubleshooting

**Why did my link return an error?** Surah 112 has four verses. Asking for [112/5](https://quran.qasra.org/112/5) returns HTTP 400 with this message.

~~~json
{
  "error": "Check the surah and ayah numbers against /surahs.",
  "attribution": "QASRA Quran API",
  "organization": "Quran and Sunnah Research Academy Foundation"
}
~~~

| If you tried… | Use this instead | Why |
| --- | --- | --- |
| `?t=t18` | [`?t=18`](https://quran.qasra.org/112/1?t=18) | The option takes a number. |
| `?t=18&t=61` | [`?t=18,61`](https://quran.qasra.org/112/1?t=18,61) | Put both IDs in one list. |
| `?t=18?f=1` | [`?t=18&f=1`](https://quran.qasra.org/112/1?t=18&f=1) | Use one question mark per link. |
| `/112/4-1` | [`/112/1-4`](https://quran.qasra.org/112/1-4) | Put the smaller verse number first. |

| HTTP status | Next step |
| --- | --- |
| 400 | Read `error`. Check the numbers, spelling and options. |
| 404 | Check the path and look up the requested ID in the directory. |
| 429 | Wait 60 seconds before trying again. |
| 503 | Retry later. If you requested a long passage, try a smaller range. |

## Report a correction

[Open an issue](https://github.com/Qasraf/qasra-quran-api/issues) with the exact public link, surah and ayah, and the translation or tafseer code. Include the wording you expected and a reference to the edition you checked. Please keep credentials and personal details out of public issues.

When quoting a translation or commentary, credit its translator or author and check the work’s reuse terms.

[Back to the beginning ↑](#qasra-quran-api)
