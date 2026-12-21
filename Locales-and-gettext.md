How the API turns a request's language into translated text, Latin included, and the rules every translatable string
follows. For how to contribute translations, see [[Translating]].

## From `Accept-Language` to gettext

1. **Negotiation.** `Negotiator::pickLanguage()` picks the request's locale from `Accept-Language` (or a calendar's own
   locale). It is used instead of PHP's `\Locale::acceptFromHttp()`, which relies on ICU and so knows nothing of Latin.
2. **Configuration.** Every handler that renders text calls `LocaleConfigurator::configure($locale)` before it
   translates anything. It sets the process-wide locale state for this one request, overwriting whatever the previous
   request in the same PHP worker left behind:
   - `setlocale(LC_ALL, …)` to an installed system locale. A locale without a region (`fr`) is completed with its likely
     region (`fr_FR`, from CLDR).
   - the `LANGUAGE` environment variable, which glibc's gettext reads before `LC_MESSAGES`, pinned to this request's
     language with English last;
   - ICU's default locale, for dates and numbers.
3. **Lookup.** The handler binds the `litcal` text domain to `i18n/`, and every `_()` and `pgettext()` call reads
   that language's catalogue.

A language whose system locale is not installed is refused with a 503 (`ServiceUnavailableException`). It never falls
back to English silently.

## Latin

Latin is handled by the same mechanism, with one difference: neither glibc nor CLDR has a Latin locale, so
`setlocale(LC_ALL, 'la')` cannot succeed.

- Every locale category stays at `C`, so numbers, collation and character classes are unaffected.
- Only `LC_MESSAGES` is switched to an installed locale: the first of `en_US.UTF-8`, `en_US.utf8`, `en_GB.UTF-8`,
  `en_GB.utf8` (`LocaleConfigurator::LATIN_MESSAGES_LOCALES`). This is needed because glibc ignores every gettext
  catalogue while `LC_MESSAGES` is `C` or `C.UTF-8`. Which of them is chosen does not matter: it only switches
  catalogues on.
- `LANGUAGE=la` then selects `i18n/la/LC_MESSAGES/litcal.po`.
- The codeset is bound to UTF-8 (`bind_textdomain_codeset`). With `LC_CTYPE` at `C`, glibc would otherwise transliterate
  the catalogue to ASCII, turning "Beatæ" into "Beatae".
- If none of the four locales is installed, a Latin request fails with a 503 like any other language. The Latin
  labels live only in the catalogue, so an English fallback would turn a Latin response English without a word.

So a client asking for `la` or `la-VA` gets the Latin catalogue, exactly as a client asking for `it` gets the Italian
one. Dates are the exception, below.

### What stays in `LatinUtils`

ICU cannot format dates in Latin, so `LatinUtils` keeps Latin month names, weekday names, their abbreviations and the
ordinals, and the date formatters and the ferial-name generator use them for Latin. These are tables of forms, not
translations, and do not belong in a catalogue.

### Hard-coded Latin moved to the catalogue

Until December 2026 many labels branched on `LitLocale::isLatin()` and returned hard-coded Latin. They moved to the
catalogue in groups, and where the old Latin and the Missale Romanum differed, the Missal's wording was adopted:

| Group                                                                                      | Status       |
|--------------------------------------------------------------------------------------------|--------------|
| "From the Common of …" phrases                                                             | done (#1226) |
| Grade, colour and season labels (`LitGrade`, `LitColor`, `LitSeason`)                      | done (#1229) |
| The "vel" / "or" joins of colours and of Masses for various needs                          | done (#1230) |
| Single labels: "Die Domini", the Eternal High Priest, "et Doctor", "post Feria IV Cinerum" | done (#1230) |
| Weekday frames of `/calendar` and `/temporale`, and the titles of Masses for various needs | done (#1230) |

What still branches on Latin is the forms in `LatinUtils` (weekday names, ordinals, months) and the code that formats
them. A new label that asks `LitLocale::isLatin()` is a mistake: add the string to the catalogue instead. Outside the
catalogue remain the Ambrosian temporale's bilingual source names (they come from the Missal data, and wait on the 2026
Latin edition), the Latin dates of `/easter`, and the country name in one Latin message, which ICU cannot give in Latin.

## Catalogues and Weblate

- **Template:** `i18n/litcal.pot`. On every push to `development`, CI regenerates it from the PHP sources (the tests
  are left out) and opens an `automated/update-pot` pull request when it changed.
- **Catalogues:** `i18n/<language>/LC_MESSAGES/litcal.po`, compiled to `litcal.mo` beside it. Both are committed: the
  API reads the `.mo` files at runtime, with no build step.
- **Weblate** (the `api-strings` component) pulls `development`, merges the new template into every catalogue, and
  commits translations, `.po` and `.mo` together, to its `weblate` branch. It then opens a "Translations update from
  Weblate" pull request.

### A pull request that edits the catalogues itself

When a change adds or rewords strings and fills in the translations in the same pull request:

1. Lock the `api-strings` component on Weblate before pushing, so nobody translates the old strings meanwhile.
2. Regenerate the template exactly as CI does, merge it into every catalogue, and compile:

   ```bash
   xgettext --from-code=UTF-8 --add-comments='translators:' --keyword="pgettext:1c,2" \
            -o i18n/litcal.pot $(git ls-files '*.php' ':!phpunit_tests')
   for f in i18n/*/LC_MESSAGES/litcal.po; do
       msgmerge --update --no-fuzzy-matching --backup=none "$f" i18n/litcal.pot
       msgfmt -c -o "${f%.po}.mo" "$f"
   done
   ```

3. After the merge, check Weblate's `weblate` branch before unlocking. The lock stops translators, not the add-on that
   merges a new template into the catalogues, so Weblate may have committed template churn meanwhile, and that churn
   then stops it from pulling. If its commits carry no translations, reset the component's repository to
   `development`, close the Weblate pull request, and unlock.

## Rules for translatable strings

### Whole phrases, never glued fragments

A label is one translatable string, never words joined in code. "From the Common" + "of" + "Martyrs" cannot be
translated where the name declines: Croatian came out as "Iz Zajedničkog of Mučenici". Each general common therefore
has one phrase, "From the Common of Martyrs", and one continuation for an alternative, "or from the Common of Virgins".
The separator between them is translatable as well (`pgettext('separator before an alternative Common', ', ')`).

When the same English is used in two places that a language may render differently, give it a context with
`pgettext()`. For example, "For Religious" as a Common (lowercase after the colon in Latin and Italian) and as a Mass
for various needs.

### Liturgical texts follow the printed books

Names of celebrations, Commons, grades, colours and seasons are not translations from the English: each language takes
the wording of its own liturgical books, and the English is itself a translation. So:

- **Latin** follows the Missale Romanum, editio typica tertia (2002): "De Communi martyrum: pro uno martyre, vel de
  Communi virginum: pro una virgine"; "violaceus", "rosaceus" (Institutio Generalis n. 346); "Tempus Quadragesimæ",
  "Sacrum Triduum paschale".
- **Ambrosian Latin** follows the Latin translation of the Italian Ambrosian Missal in force. In the Ambrosian rite the
  Italian edition is the authority and the Latin translates it: the Missale Ambrosianum editio altera (Centro
  Ambrosiano, 2026, ISBN 9788868948627) translates the 2024 Italian edition and replaced the Latin of 1981. Until the
  project has a copy of the 2026 book, Ambrosian Latin comes from the 1981 edition where it has the term (the colour the
  Italian calls "morello" is "violaceus" there, n. 321 d), and is otherwise a ruling recorded in the pull request,
  such as "Tempus post Epiphaniam" for a season the 1981 book does not have. Both are provisional until checked against
  the 2026 edition.
- **Italian** follows the Messale Romano (2020), **English** The Roman Missal (2011), and so on.

Only interface strings and the frames of output messages are translated in the ordinary sense. Translator notes
(`/**translators: … */`) point to the book a string should be copied from.

## Deploying

- The server needs the system locales of every supported language, and for Latin at least one of `en_US.UTF-8` or
  `en_GB.UTF-8`. The Docker image and CI install `locales-all`. A missing locale makes that language answer 503 rather
  than fall back to English.
- A PHP worker loads a catalogue once and keeps it until it is recycled. Reload php-fpm after deploying catalogue
  changes. #1227 tracks closing the window in which an old worker can cache a calendar rendered with the previous
  catalogue.

## Testing

- `phpunit_tests/Support/GettextLocaleTrait.php` configures a locale the way a request does and restores every piece of
  process-wide state in `tearDown()`. A test that asks an enum for Latin must use it: without configuration, gettext
  returns the English msgid.
- `LatinLabelsCatalogueTest` and `LitCommonsPhrasesTest` fail if a grade, colour, season or Common lacks a Latin entry.
- `TranslationTemplateTest` keeps the tests' own strings out of the template.
- `FerialEventNameGeneratorConsistencyTest` checks that `/temporale` names every ferial day as the Latin golden masters
  of `/calendar` do.
- The golden masters in `phpunit_tests/fixtures/golden-master/` show the rendered labels per language. Regenerate them
  with `vendor/bin/phpunit --group golden-master-generate phpunit_tests/Handlers/CalendarGoldenMasterGenerateTest.php`
  after clearing `engineCache/`.

---

**For Contributors**: ← [[Translating]] | [[Home]]
