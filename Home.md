Welcome to the LiturgicalCalendarAPI wiki!

## Authentication & RBAC (Zitadel)

The API uses [Zitadel](https://zitadel.com/) as an OIDC identity provider for authentication, role-based access control, and user management. See the following pages for details:

- [[Zitadel RBAC Overview]] - Architecture, roles, protected routes, and key components
- [[Zitadel Infrastructure Setup]] - Local development setup with Docker Compose
- [[Zitadel Production Deployment]] - Step-by-step production deployment guide
- [[Zitadel Production Security]] - Security configuration, rate limiting, HTTPS, cookies
- [[Zitadel Implementation Status]] - What's complete and what's still outstanding

## Parameters that can be used in the request to the endpoint
* ***`locale`***: can have a value of *`en`*, *`es`*, *`fr`*, *`de`*, *`it`*, *`la`*, or *`pt`* (*default*: ***`la`***). This will set the desired localization for the Calendar to *English*, *Spanish*, *French*, *German*, *Italian*, *Latin*, or *Portuguese* respectively. You can also request one of these locales using the `Accept-Language` header rather than the `locale` parameter. Example using `cURL` in `PHP`: `curl_setopt($ch, CURLOPT_HTTPHEADER, ['Accept-Language: it']);`.
* ***`epiphany`***: can have a value of *`SUNDAY_JAN2_JAN8`* or *`JAN6`* (*default*: ***`JAN6`***). Indicates whether Epiphany should fall exactly on January 6th or instead on the Sunday between January 2nd and January 8th. Traditionally it falls on January 6th in the Vatican, but each regional Conference of Bishops can opt to celebrate on the Sunday.
* ***`ascension`***: can have a value of *`THURSDAY`* or *`SUNDAY`* (*default*: ***`SUNDAY`***). Indicates whether the feast of the Ascension should fall on a Thursday or on a Sunday. Traditionally in the Vatican it falls on a Thursday, but for pastoral reasons each regional Conference of Bishops can opt to celebrate on Sunday.
* ***`corpus_christi`***: can have a value of *`THURSDAY`* or *`SUNDAY`* (*default*: ***`SUNDAY`***). Indicates whether the feast of Corpus Christi should fall on a Thursday or on a Sunday. Traditionally in the Vatican it falls on a Thursday, but for pastoral reasons each regional Conference of Bishops can opt to celebrate on Sunday.
* ***`national_calendar`***: supported values as of v2.8 are *`VATICAN`*, *`ITALY`*, and *`USA`*. This will take precedence over the previous parameters. For example, a value of `ITALY` will automatically set `locale` to `IT`, `epiphany` to `JAN6`, `ascension` to `SUNDAY` and `corpuschristi` to `SUNDAY`, and it will add to / modify the calendar with those celebrations that are proper to the Italian Missal. Similarly a value of `USA` will automatically set `locale` to `EN`, `epiphany` to `SUNDAY_JAN2_JAN8`, `ascension` to `SUNDAY` and `corpuschristi` to `SUNDAY`, and will add to / modify the calendar with the celebrations that are proper to the English USA Missal. A value of `VATICAN` will set `locale` to `LA`, `epiphany` to `JAN6`, `ascension` to `THURSDAY` and `corpuschristi` to `THURSDAY` (even though these last two might change from to year within the Vatican).
* ***`diocesan_calendar`***: only supported value as of v2.8 is *`DIOCESIDIROMA`*, (a value of `DIOCESILAZIO` is equivalent to `DIOCESIDIROMA` as of v2.8). This will take precedence over the previous parameters. For example, a value of `DIOCESIDIROMA` will automatically set `nationalcalendar` to `ITALY`, and will add to / modify the calendar with those celebrations that are proper to the Diocese of Rome, based on the calendar for Italy.
* ***`year`***: can have a value starting from *`1970`* and a maximum value of *`9999`* (*default*: ***current year***). For the time being, this endpoint only calculates the Liturgical Calendar that follows the reform of the Second Vatican Council, starting from the publishing of the *Editio Typica* of the Roman Missal in 1970. Perhaps in future updates information from the calendar preceding the Second Vatican Council will be added, in order to have a greater historical range from the endpoint.
* ***`return_type`***: can have a value of *`JSON`*, *`XML`*, or *`ICS`* (*default*: ***`JSON`***). Indicates the format of the data that will be returned by the endpoint. **N.B.** the desired data type should also be detected from the `Accept` header set by the requesting client, if not indicated by means of the `return_type` parameter; in this case, possible values are `application/json`, `application/xml`, and `text/calendar`. Using the `Accept` header is the preferred method.
* ***`year_type`***: can have a value of *`CIVIL`* or *`LITURGICAL`* (*default*: ***`LITURGICAL`***). The liturgical calendar begins with the first Sunday of Advent and ends with Saturday of the 34th week of Ordinary Time. The civil calendar instead will give results from January 1st to December 31st.

**N.B.** The parameter names are expected to be in lowercase characters. The parameter values are expected to be in uppercase characters.

A sample request to the endpoint could look like this:

https://litcal.johnromanodorazio.com/api/dev/?year=2020&epiphany=SUNDAY_JAN2_JAN8&ascension=SUNDAY&corpus_christi=SUNDAY&return_type=JSON&locale=en

If no parameters are given, the default values indicated above will be used.

Both **POST** and **GET** requests can be made. In the case of **POST** requests, the request body can have a content type that is either JSON encoded (`application/json` or FORM encoded (`application/x-www-form-urlencoded`). FORM encoding is the default for jQuery AJAX requests and for cURL requests, in any case a JSON encoded request body will also work if you set the request **Content-Type** header to `application/json`.

_(See the Open API documentation [here](https://litcal.johnromanodorazio.com/dist/ "https://litcal.johnromanodorazio.com/dist/").)_

## Structure of the data returned by requests to the endpoint
For simplicity we will only take into consideration the structure of a response with JSON data.
Two object keys are returned:
1. **`litcal`**: is an array of object that represent the liturgical events generated for the calendar requested. Example value of the `litcal` key (limited to two of the generated events):
    ```javascript
    "litcal": [
      {
        "event_key": "MotherGod",
        "name":"SOLLEMNITAS SANCT\u00c6 DEI GENITRICIS MARI\u00c6",
        "color":"white",
        "type":"fixed",
        "grade":6,
        "common":"",
        "date":"1609459200",
        "display_grade":"",
        "event_idx":44,
        "liturgical_year":"ANNUM B",
        "has_vigil_mass":true,
        "has_vesper_i":true,
        "has_vesper_ii":true
      },
      {
        "event_key": "StsBasilGreg",
        "name":"Sancti Basilii Magni et Gregorii Nazianzeni, episcoporum et Ecclesiae doctorum",
        "color":"white",
        "type":"fixed",
        "grade":3,
        "common":"Proper",
        "date":"1577923200",
        "display_grade":"",
        "event_idx":158
      }
    }
    ```
    Each of the events generated is represented as an object whose key => value pairs give the necessary information about the liturgical event:
    * `name`   : A localized string with the full name of the liturgical event ready for display
    * `color`  : The liturgical color associated with this liturgical event. Some events might have multiple possible liturgical colors, for examples memorials of saints where there is a choice between Commons. In these cases, the multiple possible colors are separated by a pipe character `|` in the same order as the relative possible Commons indicated in the `common` property. The color value is always in English, so that it can be used as is for generation of CSS styling rules especially if used as inline styles. Localization of these values is up to the requesting application which is in charge of creating the display, for example a value of `red|white` can be split on the pipe character and these values used for CSS styling, and a string could be created in Latin for display purposes: `'ruber vel album'`
    * `type`   : The type of celebration, whether *fixed* or *mobile* (*fixed* celebrations have the same date every year, *mobile* celebrations are calculated either based on the date of Easter or because they always fall on the same day of the week within a specific time frame)
    * `grade`  : The logical importance of the celebration, represented as a number from 0 to 7, used to calculate precedence compared to other possible events. The importance or precedence value will determine whether one event may suppress another event or have it moved to the next possible open slot according to certain criteria. A general association with liturgical terminology could be something like this:
      - `0` = WEEKDAY
      - `1` = COMMEMORATION
      - `2` = OPTIONAL MEMORIAL
      - `3` = MEMORIAL
      - `4` = FEAST
      - `5` = FEAST OF THE LORD
      - `6` = SOLEMNITY
      - `7` = event that has precedence over a solemnity
    
    However this association is not suitable for displaying the actual *grade* (or *'rank'*) of the festivity in liturgical terms, because some events have a logical importance that does not correspond with their portrayed grade, for example "All Souls Day" is called a "Commemoration" and yet it is given the same importance as a solemnity. Thus "All Souls Day" will have a grade of 6, but should be displayed as "Commemoration" rather than as "Solemnity". See the `display_grade` property which would contain the actual liturgical grade associated with the event, suitable for display.
    * `common` : Indicates whether the liturgical texts for the celebration (in the case of memorials of saints) can be found in the Proper of Saints in the Roman Missal, or whether in the various Commons. In the former case the value will be simply `Proper`, in the latter case there will be a more complex construct:
      - if it is possible to use liturgical texts from more than one common, the multiple possible commons will be listed as a comma separated list `,`
      - each common has multiple categories of persons, with liturgical texts that are suitable for the specific category. The common and the specific category within the common will be separated by a colon `:`
      An example value of the `common` property: `"Pastors:For a Bishop,Doctors"`. This means that it is possible to choose the liturgical texts either from the *Common of Pastors* or from the *Common of Doctors*; in the former case, the liturgical texts should be taken from the specific category *For a Bishop*. A textual representation ready for display would be something like this: *From the common of Pastors: For a Bishop; or from the Common of Doctors*. Please refer to the example scripts, whether the PHP example or the Javascript example, in order to understand better how to handle the interpretation and localization of these values, with all possible cases. 
    * `date`   : a PHP style unix timestamp in UTC time. The actual time (hours, minutes, seconds) should be a zero value seeing that we deal only with all day events, and time is not of importance. For use in **Javascript**, multiply this value by 1000, because Javascript uses `milliseconds` whereas **PHP** uses `seconds` as a base for a UNIX timestamp. The timestamp value should be dealt with accordingly in each programming language used: as is if the language uses seconds as a base, or multiplying by 1000 if it uses milliseconds as a base.
    * `display_grade` : a string which will be empty unless the grade of the festivity to be displayed does not correspond with the grades generally associated with the `grade` property (such as "All Souls Day" or )
    * `liturgical_year` : the cycle of liturgical years that this event corresponds to. This property will only be present for events where it is applicable (Sundays and Weekdays of Ordinary Time or those liturgical events whose texts are based on the liturgical cycle), as can be noted in the sample data above. When present, it will have a localized value of `YEAR A`, `YEAR B`, or `YEAR C` for festive events or a value of `YEAR I`, `YEAR II` for weekday events (if an application makes a request for the Italian language, the values will contain `ANNO` instead of `YEAR`, and likewise for any localization requested).
    * `has_vigil_mass` : boolean value to indicate whether there is a vigil Mass associated with this festivity on the preceding day. This property will only be present for liturgical events that would normally have Vigil Masses (Solemnities, Feasts of the Lord, Sundays...).
    * `hasVesperI` : boolean value to indicate whether or not the first vespers for the festivity should be celebrated on the preceding day. This property will only be present for liturgical events that would normally have First Vespers (Solemnities, Feasts of the Lord, Sundays...).
    * `has_vesper_ii` : boolean value to indicate whether or not the second vespers for the festivity should be celebrated in the evening of the same day. This property will only be present for liturgical events that would normally have Second Vespers (Solemnities, Feasts of the Lord, Sundays...).
    * `is_vigil_mass` : boolean value to indicate whether the current celebration is a Vigil Mass for a festivity which will be celebrated on the following day. This property will only be present for liturgical events that are actually Vigil Mass events, therefore it will always have a value of true when it is present.
    * `event_idx` : unique index number which indicates the order in which the liturgical event was generated by the API's engine / algorithm. Can be useful to order multiple events on the same day, in the order in which they were generated (which should usually correspond with the order of importance).

2. **`settings`**: has a value which is an object who's key => value pairs reflect the settings used in the request to produce this specific calendar. These are useful more or less just as feedback so that we can be sure that the calendar was effectively produced with the requesting settings. Example value of the `Settings` key:
   ```javascript
   "settings":{
     "year":2020,
     "epiphany":"JAN6",
     "ascension":"SUNDAY",
     "corpus_christi":"SUNDAY",
     "Locale":"LA",
     "return_type":"JSON"
   }
   ```

3. **`metadata`**: gives a little more context about how the Calendar was generated. There are four properties:
    * `version`: current version of the endpoint to which the request was sent
    * `request_headers`: a JSON encoded string of the request headers that the API received from the requesting party, and which may have influenced the generation of the Calendar (for example, the `Accept` and the `Accept-Language` headers)
    * `solemnities`: an array containing all of the Liturgical events that were added to the Solemnities collection
    * `feasts`: an array containing all of the Liturgical events that were added to the Feasts collection
    * `memorials`: an array containing all of the Liturgical events that were added to the Memorials collection

4. **`messages`**: has a value which is an array containing all of the significant operations done in the calculation of the requested Liturgical Calendar, with links to the Decrees of the Congregation for Divine Worship where applicable. Useful for understanding how or why the calculations were done, and what changes have been applied in the generation of the Calendar. A small sample portion of data that can be returned:
    
    ```javascript
    "messages": [
        "<i>'4th Sunday of Ordinary Time'<\/i> is superseded by a Solemnity in the year 2020.",
        "<i>'31st Sunday of Ordinary Time'<\/i> is superseded by a Solemnity in the year 2020.",
        "<i>'11th Sunday of Ordinary Time'<\/i> is superseded by a Solemnity in the year 2020.",
        "The Feast <i>'Saints Philip and James, Apostles'<\/i>, usually celebrated on May 3rd, is suppressed by a Sunday or a Solemnity in the year 2020.",
        "The Feast <i>'Visitation of the Blessed Virgin Mary'<\/i>, usually celebrated on May 31st, is suppressed by a Sunday or a Solemnity in the year 2020.",
        "The Feast <i>'Saint Luke the Evangelist'<\/i>, usually celebrated on October 18th, is suppressed by a Sunday or a Solemnity in the year 2020.",
        "The Feast <i>'Saint John, Apostle and Evangelist'<\/i>, usually celebrated on December 27th, is suppressed by a Sunday or a Solemnity in the year 2020.",
        "<i>'First day before Epiphany'<\/i> is superseded the Memorial <i>'Saints Basil the Great and Gregory Nazianzen, bishops and doctors'<\/i> in the year 2020.",
        "The Memorial <i>'Saints Timothy and Titus, bishops'<\/i>, usually celebrated on January 26th, is suppressed by a Sunday, a Solemnity or a Feast in the year 2020.",
        "The Memorial <i>'Saint Polycarp, bishop and martyr'<\/i>, usually celebrated on February 23rd, is suppressed by a Sunday, a Solemnity or a Feast in the year 2020.",
        "The Memorial <i>'Saints Perpetua and Felicity, martyrs'<\/i> falls within the Lenten season in the year 2020, rank reduced to Commemoration.",
        "The Memorial <i>'Saint John Baptist de la Salle, priest'<\/i> falls within the Lenten season in the year 2020, rank reduced to Commemoration."
    ]
    ```

