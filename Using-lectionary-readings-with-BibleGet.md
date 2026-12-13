# Using lectionary readings with BibleGet

Events returned by `/calendar` carry a `readings` object (see [[API Reference]]), with the scripture citations of
the Lectionary for that event: `first_reading`, `responsorial_psalm`, `second_reading`, `gospel_acclamation`,
`gospel`, and more fields for the Easter Vigil and for vigil Masses. The citations are written the way the
liturgical books of each language print them. They are meant to be displayed, so they are **not** always
queries that the [BibleGet API](https://query.bibleget.io/) can resolve as they are.

This page lists what a client has to change before sending a citation to BibleGet's `/quote` endpoint, and what
it can send as it is.

## Send one citation per request

BibleGet works out the notation **once for the whole query string**:

- a string that contains a `:` is read as American notation;
- a string without a `:` is read as European notation.

So a query that joins an English and an Italian citation with `;` (`Philemon 1:7-20;Filemone 1,7-20`) is read
wrongly. Send each citation on its own, or join only citations that use the same notation.

## Notation by language

| Notation | Chapter–verse | Verse list | Example                | Lectionary languages              |
|----------|---------------|------------|------------------------|-----------------------------------|
| American | `:`           | `,`        | `Matthew 11:25-27, 29` | `en`, and so far `fr`, `la`, `nl` |
| European | `,`           | `.`        | `Matteo 11, 25-27.29`  | `it`, `hr`                        |

BibleGet reads both notations, and spaces do not matter. Most citations can be sent as they are.

## What BibleGet already handles

| Feature in the data                 | Example                   | What to do                                  |
|-------------------------------------|---------------------------|---------------------------------------------|
| `Cf.` prefix                        | `Cf. Matthew 11:25`       | nothing: BibleGet strips `Cf.`, `Cfr.`      |
| Parts of a verse                    | `Psalm 71:14-15ab`        | nothing: `a`, `ab`, `1b-e` are understood   |
| Book names in the citation language | `Giovanni 6, 63c.68c`     | nothing: pick a version in that language    |
| Empty string                        | `""`                      | skip it: the data has no citation there yet |

## Psalm numbers

Each language cites psalms in the numbering its own liturgical books use (this is enforced by
`composer lint:lectionary-psalms`):

| Language | Form             | Example          |
|----------|------------------|------------------|
| `en`     | bare Hebrew      | `Psalm 89`       |
| `hr`     | bare Hebrew      | `Ps 89`          |
| `it`     | Vulgate (Hebrew) | `Salmo 88 (89)`  |
| `fr`     | Vulgate (Hebrew) | `Psaume 88 (89)` |
| `la`     | Vulgate (Hebrew) | `Psalmo 88 (89)` |
| `nl`     | Hebrew (Vulgate) | `Psalm 89 (88)`  |
| `es`     | Hebrew (Vulgate) | `Salmo 89 (88)`  |

BibleGet reads a bare psalm number as Hebrew, and when a citation gives two numbers it takes the larger one as
Hebrew, whichever is in parentheses. So all these forms resolve to the right psalm without changes. See BibleGet's
[Psalms Numbering](https://github.com/BibleGet-I-O/endpoint/wiki/Psalms-Numbering) page.

**Never drop the parenthesised number.** A bare Vulgate number (`Salmo 88`) would be read as Hebrew 88, a different
psalm.

Many Italian psalm citations give no verses (`Salmo 39 (40)`), because the source does not list them. Those return
the whole psalm. That is a limitation of the data, not something a client can fix.

## One-chapter books: insert the chapter

Obadiah, Philemon, 2 John, 3 John and Jude have only one chapter. Liturgical books cite them by verse, with no
chapter: the USCCB prints `Jude 17, 20b-25`, and the Italian data has `Filemone 7-20`. BibleGet reads the first number of a
reference as a chapter, so it looks for Jude 17 or Philemon 7–20 and finds nothing. Whether BibleGet itself can
learn to read these is discussed in [BibleGet-I-O/endpoint#300](https://github.com/BibleGet-I-O/endpoint/issues/300).
Until then, **insert chapter 1** before sending:

| In the data               | Send to BibleGet                      |
|---------------------------|---------------------------------------|
| `Jude 17, 20b-25`         | `Jude 1:17, 20b-25`                   |
| `Philemon 7-20`           | `Philemon 1:7-20`                     |
| `Philemon 9-10, 12-17`    | `Philemon 1:9-10, 12-17`              |
| `2 John 4-9`              | `2 John 1:4-9`                        |
| `3 John 5-8`              | `3 John 1:5-8`                        |
| `Filemone 7-20`           | `Filemone 1,7-20`                     |
| `Filemone 1, 9b-10.12-17` | unchanged: it already has the chapter |

Use the separator of the citation's own notation: `1:` for American, `1,` for European. When the rest of the
citation has no separator at all (`7-20`), either one works, but keep the notation of the language so that the
citation can still be joined with others of the same language.

Watch for `1` followed by a comma in European notation: `Filemone 1, 9b-10` already has its chapter. In American
notation, `Philemon 1, 9` would mean verses 1 and 9 and needs `1:` in front.

As of December 2026, only the `en` and `it` lectionary data cite these books. The names to look for are:

| Language | Obadiah | Philemon | 2 John     | 3 John     | Jude  |
|----------|---------|----------|------------|------------|-------|
| `en`     | Obadiah | Philemon | 2 John     | 3 John     | Jude  |
| `it`     | Abdia   | Filemone | 2 Giovanni | 3 Giovanni | Giuda |

### Example (JavaScript)

```javascript
const ONE_CHAPTER_BOOKS = {
    en: ['Obadiah', 'Philemon', '2 John', '3 John', 'Jude'],
    it: ['Abdia', 'Filemone', '2 Giovanni', '3 Giovanni', 'Giuda'],
};
const EUROPEAN_LANGUAGES = new Set(['it', 'hr']);

/**
 * Turn a lectionary citation into a query BibleGet can resolve.
 * @param {string} citation e.g. "Jude 17, 20b-25"
 * @param {string} locale   the locale of the readings, e.g. "en_US" or "it"
 * @returns {string}
 */
function toBibleGetQuery(citation, locale) {
    const lang = locale.split(/[-_]/)[0].toLowerCase();
    const european = EUROPEAN_LANGUAGES.has(lang);
    for (const book of ONE_CHAPTER_BOOKS[lang] ?? []) {
        const match = citation.match(new RegExp(`^((?:Cf\\.\\s*)?${book})\\s+(\\d.*)$`));
        if (match === null) {
            continue;
        }
        const [, name, rest] = match;
        const hasChapter = european ? /^1\s*,/.test(rest) : rest.includes(':');
        if (hasChapter) {
            return citation;
        }
        return `${name} ${european ? '1,' : '1:'}${rest}`;
    }
    return citation;
}

toBibleGetQuery('Jude 17, 20b-25', 'en');          // "Jude 1:17, 20b-25"
toBibleGetQuery('Filemone 7-20', 'it');            // "Filemone 1,7-20"
toBibleGetQuery('Filemone 1, 9b-10.12-17', 'it');  // unchanged
toBibleGetQuery('Matthew 11:25-27', 'en');         // unchanged
```

## Choosing a version

Send the citation with a BibleGet version in the same language, for example `NABRE` for `en` and `CEI2008` for
`it`. The verse numbers in the lectionary follow that language's own Bible, so a version in another language can
number some verses differently (see BibleGet's
[Versification Differences](https://github.com/BibleGet-I-O/endpoint/wiki/Versification-Differences) page).
