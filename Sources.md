This page lists the books, documents and websites that the calendar's rules, celebrations and readings come from. For how that data is organised in the repository, see [[Source data]].

The Missals, the Martyrology, the OLM and the CEI lectionaries were consulted as PDF copies of the printed books. When sources disagree, the printed liturgical book comes before a website, and a calendar follows the books of its own bishops' conference.

# Liturgical rules

How the calendar is calculated: the dates of movable celebrations, their rank, and what happens when two fall on the same day.

| Source | Used for |
|--------|----------|
| [*Mysterii Paschalis*](https://www.vatican.va/content/paul-vi/la/motu_proprio/documents/hf_p-vi_motu-proprio_19690214_mysterii-paschalis.html) (Paul VI, 14 February 1969), with the *Universal Norms on the Liturgical Year and the Calendar* | Seasons, ranks, the table of liturgical days, transfers |
| *General Instruction of the Roman Missal*, with national adaptations | Rules that belong to the Mass, for example the US adaptation of no. 373 on the Day of Prayer for the Legal Protection of Unborn Children |
| The [website of the Dicastery for Divine Worship and the Discipline of the Sacraments](https://www.cultodivino.va/it/documenti.html) | Decrees, notes and *responsa ad dubia*, for example how coinciding celebrations are resolved |
| [*Notitiae*](https://www.cultodivino.va/it/rivista-notitiae.html), the Dicastery's review, published in PDF format on the same website | Decrees printed in full, concessions to particular calendars, *responsa ad dubia* |

Three texts printed in *Notitiae* govern how national, diocesan and religious calendars are drawn up:

- the instruction *Calendaria particularia*, 24 June 1970 (Notitiae 6 [1970] 348);
- *Normae circa Patronos constituendos*, 19 March 1973 (Notitiae 9 [1973] 263);
- the letter *De Calendariis particularibus*, February 1974 (Notitiae 10 [1974] 87–88).

The calendar-relevant acts in the 1965–2022 volumes are catalogued in [`docs/decrees/`](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/tree/development/docs/decrees). That catalogue is a survey: an entry changes a calendar only when someone adds it to the source data.

# Celebrations

## General Roman Calendar

| Source | Used for |
|--------|----------|
| *Missale Romanum*, editio typica, 1970 | The base calendar of the saints |
| *Missale Romanum*, editio typica tertia, 2002 | Celebrations added by that edition |
| *Missale Romanum*, editio typica tertia emendata, 2008 | Celebrations added by that edition |
| Decrees of the Dicastery for Divine Worship, on [its website](https://www.cultodivino.va/it/documenti/atti-del-dicastero.html), on [vatican.va](https://www.vatican.va/roman_curia/congregations/ccdds/index_it.htm) and in *Notitiae* | Celebrations added or changed since, such as Mary, Mother of the Church (2018) or St John Henry Newman (2025) |
| *Martyrologium Romanum*, 2004 | Consulted for the names and titles of saints |

The 1971 and 1975 editions of the *Missale Romanum* are also recognised, but have no separate data of their own.

Each decree in [`decrees.json`](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/blob/development/jsondata/sourcedata/rite/roman/decrees/decrees.json) has its date, a link to the text, and its protocol number where known.

## National and diocesan calendars

| Calendar | Source |
|----------|--------|
| United States | *The Roman Missal*, USCCB, 2011 |
| Italy | *Messale Romano*, CEI, 1983; the third edition (2020) for names |
| Canada | *The Roman Missal*, CCCB, 2011 |
| Netherlands and its dioceses | The calendar of saints supplied by the [Vereniging voor Latijnse Liturgie](https://www.latijnseliturgie.nl/) |
| Croatia | No printed book recorded yet. St Joseph as patron cites an [article of the Croatian Franciscans](https://hfranciskanci.com/sveti-josip-zastitnik-hrvatske/) |
| Other dioceses | No source recorded yet |

## Ambrosian rite

| Source | Used for |
|--------|----------|
| *Messale Ambrosiano*, 2024, with its norms (*praenotanda*) and calendar | Rules, celebrations and ranks |
| [The Archdiocese of Milan's daily ordo](https://www.chiesadimilano.it/almanacco/letture-rito-ambrosiano/) | Checking transferred celebrations against published dates |

# Lectionary readings

| Source | Used for |
|--------|----------|
| *Ordo lectionum Missae* (OLM), editio typica altera, 1981 | The main reference, in Latin. The readings in every language start from it (see below) |
| The printed CEI lectionaries: *Domenicale e festivo* A, B and C; *Feriale* (*Tempi forti*, *Tempo ordinario* odd and even years); *Per le celebrazioni dei santi* | Italy, and celebrations that the OLM does not have |
| [USCCB daily readings](https://bible.usccb.org/) | United States |
| [CEI daily readings](https://www.chiesacattolica.it/liturgia-del-giorno/) | Checking the Italian readings |

The OLM is the Church's own list of readings for the Roman rite, and the lectionaries of each language are made from it. It is therefore first of all the source of the **Latin** readings, and the other languages follow from there:

- **English, Italian and Croatian** have the OLM's citations, written the way each language writes them.
- **French and Dutch** are meant to follow the OLM too, but so far only a small part is filled in. That part has not yet been corrected against the OLM: 328 of its 356 citations, not counting the psalms, agree with it.

A bishops' conference may print other verses than the OLM. Those differences are kept apart from the language's own file: see [#1126](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/issues/1126).

The US *Lectionary for Mass* has never been released as a PDF. If you own the printed book, you can help with the [list of citations to check](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/issues/1126#issuecomment-7754092341).

Psalm numbers follow the books of each language. The sources for each one, and every case where a printed book was not followed, are in the [lectionary README](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/blob/development/jsondata/sourcedata/rite/roman/lectionary/README.md).

## What is still missing

As of 16 December 2026. Gospel acclamations are not counted, because the books print some of them without a citation.

The OLM covers the whole temporale and the saints in the calendar up to 1981. It does not cover 33 later celebrations: 22 from the 2002 and 2008 Missals and 11 added by decree. Their readings have to come from the decrees or from national lectionaries.

| Language | Temporale | Saints |
|----------|-----------|--------|
| English | Complete | Missing: St John Henry Newman |
| Italian, Croatian | Complete | Missing: St Juan Diego and 10 of the 11 celebrations added by decree |
| Latin | Complete | Missing: the 22 celebrations from the 2002 and 2008 Missals and 9 of the 11 added by decree |
| French, Dutch | Mostly empty ([being filled](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/pull/1147)) | Partly filled, mostly January to early July |
| Spanish, German, Portuguese and others | No readings | No readings |

- **National celebrations** have no readings yet in the United States, Canada and the Netherlands. The European feast of St Teresa Benedicta of the Cross has none either.
- **Diocesan celebrations** have readings only for the Diocese of Rome.
- **The Ambrosian rite** has no lectionary data yet.
- **The extended Vigil of Pentecost** is not fully represented ([#497](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/issues/497)).
- **Some Dutch citations** have Latin book names ([#1117](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/issues/1117)).

# Helping with sources

If you can tell us where a calendar's data comes from, or you have a printed book that disagrees with it, please [open an issue](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/issues/new/choose). Include the title, the publisher, the year and the page.

---

**For Liturgists**: ← [[Editing calendars and tests]] | [[Home]]
