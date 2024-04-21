# Frontend
The Unit Test frontend can be found at https://litcal-tests.johnromanodorazio.com. This interface has a repository of it's own, the source code is at https://github.com/Liturgical-Calendar/UnitTestInterface .

It gathers information about current available Unit Tests via the `LitCalTestsIndex.php` [endpoint](https://litcal.johnromanodorazio.com/api/dev/LitCalTestsIndex.php), which is curated in the `LiturgicalCalendarAPI` repository alongside the API itself.

It communicates with the Unit Test backend via websocket, sending requests for tests to be run, gathering the results and updating the UI based on those results.

# Backend
The Unit Test backend is a websocket server listening at https://litcal-test.johnromanodorazio.com.

## Websocket server
The backend websocket server is created in the PHP script [LitCalTestServer.php](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/blob/development/LitCalTestServer.php) which is also curated in the `LiturgicalCalendarAPI` repository alongside the API itself.

## System service
The PHP websocket server is run as a system service defined in `/etc/systemd/system/litcal-tests.service` as follows:
```
[Unit]
Description=LitCal Unit tests service
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
User=**********
Group=*********
WorkingDirectory=/**********/api/dev/
Restart=always
RestartSec=1
ExecStart=/usr/bin/env php8.1 /**********/api/dev/LitCalTestServer.php

[Install]
WantedBy=multi-user.target
```

## LitCalHealth class
The websocket server `LitCalTestServer.php` depends on the `LitCalHealth` class which is also curated in the `LiturgicalCalendarAPI` repository ([LitCalHealth.php](https://github.com/Liturgical-Calendar/LiturgicalCalendarAPI/blob/development/LitCalHealth.php))

The `LitCalHealth` class can run single unit tests requested by the frontend, as it has knowledge of the available tests in the same way that the `LitCalTestsIndex.php` [endpoint](https://litcal.johnromanodorazio.com/api/dev/LitCalTestsIndex.php) gathers the same information for the frontend.