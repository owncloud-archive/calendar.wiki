This is a draft! Things may be subject to change.
Interfaces:
===========
Calendar:
---------
* INDEX: GET /index.php/apps/calendar/v1/calendars
* SHOW: GET /index.php/apps/calendar/v1/calendars/_id_
* CREATE: POST /index.php/apps/calendar/v1/calendars
* UPDATE: PUT /index.php/apps/calendar/v1/calendars/_id_
* DELETE: DELETE /index.php/apps/calendar/v1/calendars/_id_

Replace _id_ with a calendarURI like `local::work`.

Objects:
--------
EVENTS ONLY:
* INDEX: GET /index.php/apps/calendar/v1/calendars/_id_/events
* SHOW: GET /index.php/apps/calendar/v1/calendars/_id_/events/_uid_
* CREATE: POST /index.php/apps/calendar/v1/calendars/_id_/events
* UPDATE: PUT /index.php/apps/calendar/v1/calendars/_id_/events/_uid_
* DELETE: DELETE /index.php/apps/calendar/v1/calendars/_id_/events/_uid_

JOURNALS ONLY:
* INDEX: GET /index.php/apps/calendar/v1/calendars/_id_/journals
* SHOW: GET /index.php/apps/calendar/v1/calendars/_id_/journals/_uid_
* CREATE: POST /index.php/apps/calendar/v1/calendars/_id_/journals
* UPDATE: PUT /index.php/apps/calendar/v1/calendars/_id_/journals/_uid_
* DELETE: DELETE /index.php/apps/calendar/v1/calendars/_id_/journals/_uid_

TODOS ONLY:
* INDEX: GET /index.php/apps/calendar/v1/calendars/_id_/todos
* SHOW: GET /index.php/apps/calendar/v1/calendars/_id_/todos/_uid_
* CREATE: POST /index.php/apps/calendar/v1/calendars/_id_/todos
* UPDATE: PUT /index.php/apps/calendar/v1/calendars/_id_/todos/_uid_
* DELETE: DELETE /index.php/apps/calendar/v1/calendars/_id_/todos/_uid_

Structure of data:
==================
Calendar:
--------
```json
{
  "displayname" : "Work",
  "backend" : "local",
  "uri" : "work",
  "owner" : {
    "userid" : "developer42",
    "displayname" : "developer42"
  },
  "ctag" : 0,
  "url" : "https://owncloud/index.php/apps/calendar/calendars/local-work",
  "color" : "#000000",
  "order" : 0,
  "enabled" : true,
  "components" : {
    "vevent" : true,
    "vjournal" : false,
    "vtodo" : true
  },
  "timezone" : {
    "stdOffset" : 3600,
    "dstOffset" : 7200,
    "name" : "Europe/Berlin"
  },
  "user" : {
    "userid" : "developer42",
    "displayname" : "developer42"
  },
  "cruds" : {
    "create" : true,
    "update" : true,
    "delete" : true,
    "code" : 31,
    "read" : true,
    "share" : true
  }
}
```
to change:

* replace timezone block with a json representation of a [VTimeZone](http://www.kanzaki.com/docs/ical/vtimezone.html) block

Objects:
--------
The objects api uses raw jcal.
Examples will be added soon.

Simple example:
```json
[ "vcalendar",
  [ [ "version",
      {  },
      "text",
      "2.0"
    ],
    [ "prodid",
      {  },
      "text",
      "-//Sabre//Sabre VObject 3.1.4//EN"
    ],
    [ "calscale",
      {  },
      "text",
      "GREGORIAN"
    ]
  ],
  [ [ "vevent",
      [ [ "uid",
          {  },
          "text",
          "bahn20131227081600"
        ],
        [ "summary",
          {  },
          "text",
          "Berlin Hbf (tief) -> Hamburg Dammtor"
        ],
        [ "dtstart",
          { "tzid" : "Europe/Berlin",
            "x-oc-rfc8601" : "2013-12-27T08:16:00+0100"
          },
          "date-time",
          "2013-12-27T08:16:00"
        ],
        [ "dtend",
          { "tzid" : "Europe/Berlin",
            "x-oc-rfc8601" : "2013-12-27T10:06:00+0100"
          },
          "date-time",
          "2013-12-27T10:06:00"
        ],
        [ "x-oc-uri",
          {  },
          "text",
          "owncloud-f6b0d649f6204411a5ed19c4dfdhuha.ics"
        ],
        [ "x-oc-etag",
          {  },
          "text",
          "c906b5eb56704071ac2550a710c43206"
        ],
        [ "x-oc-ruds",
          {  },
          "integer",
          27
        ]
      ],
      [  ]
    ] ]
]
```