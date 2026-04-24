# Using the API on your website

The Liturgical Calendar API provides liturgical calendar data that can be displayed on any website.
The easiest way to get started is through one of the official component libraries, which handle API
communication and UI rendering.

## Component libraries

### JavaScript (NPM)

The [liturgy-components-js](https://github.com/Liturgical-Calendar/liturgy-components-js) package
provides ES6 module components for building liturgical calendar interfaces in the browser:

- **WebCalendar** — renders a full liturgical calendar as an HTML table
- **LiturgyOfTheDay** — displays today's liturgical events
- **LiturgyOfAnyDay** — look up the liturgy for any date (with date picker controls)
- **CalendarSelect** — dropdown to choose between available national and diocesan calendars
- **ApiOptions** — UI controls for configuring API request parameters
- **ApiClient** — handles API requests and content negotiation

Install via NPM or Yarn:

```bash
npm install liturgy-components-js
```

See the [package README](https://github.com/Liturgical-Calendar/liturgy-components-js#readme) for
installation, usage examples, and the full component API.

### PHP (Composer)

The [liturgy-components-php](https://github.com/Liturgical-Calendar/liturgy-components-php) package
provides server-side PHP components:

- **WebCalendar** — renders a liturgical calendar as an HTML table
- **CalendarSelect** — generates a `<select>` element for choosing calendars
- **ApiOptions** — generates form controls for API parameters

Install via Composer:

```bash
composer require liturgical-calendar/components
```

See the [package README](https://github.com/Liturgical-Calendar/liturgy-components-php#readme) for
installation, usage examples, and the full component API.

## Interactive exploration

The [usage page](https://litcal.johnromanodorazio.com/usage.php) provides an interactive overview
of the API, including calendar subscription URLs, request parameter configuration, and live previews.

## Liturgy of any Day

A ready-made page for looking up the liturgy on any given date is available at
<https://litcal.johnromanodorazio.com/liturgyOfAnyDay.php>. This page is built with the
`liturgy-components-js` library and can serve as a reference implementation.

## Alexa skill

An Amazon Alexa newsbrief skill that reads the Liturgy of the Day is available at
<https://github.com/Liturgical-Calendar/AmazonAlexa-newsbrief>.
