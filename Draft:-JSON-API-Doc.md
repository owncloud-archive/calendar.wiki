This is a draft! Things may be subject to change.
Interfaces:
===========
Calendar:
---------
* INDEX: GET /index.php/apps/calendar/calendars
* SHOW: GET /index.php/apps/calendar/calendars/<id>
* CREATE: POST /index.php/apps/calendar/calendars
* UPDATE: PUT /index.php/apps/calendar/calendars/<id>
* DELETE: DELETE /index.php/apps/calendar/calendars/<id>

Replace <id> with a calendarURI like local-work.

Objects:
--------
ALL OBJECTS:
* INDEX: GET /index.php/apps/calendar/calendars/<id>/objects
* SHOW: GET /index.php/apps/calendar/calendars/<id>/objects/<uid>
* CREATE: POST /index.php/apps/calendar/calendars/<id>/objects
* UPDATE: PUT /index.php/apps/calendar/calendars/<id>/objects/<uid>
* DELETE: DELETE /index.php/apps/calendar/calendars/<id>/objects/<uid>

EVENTS ONLY:
* INDEX: GET /index.php/apps/calendar/calendars/<id>/events
* SHOW: GET /index.php/apps/calendar/calendars/<id>/events/<uid>
* CREATE: POST /index.php/apps/calendar/calendars/<id>/events
* UPDATE: PUT /index.php/apps/calendar/calendars/<id>/events/<uid>
* DELETE: DELETE /index.php/apps/calendar/calendars/<id>/events/<uid>

JOURNALS ONLY:
* INDEX: GET /index.php/apps/calendar/calendars/<id>/journals
* SHOW: GET /index.php/apps/calendar/calendars/<id>/journals/<uid>
* CREATE: POST /index.php/apps/calendar/calendars/<id>/journals
* UPDATE: PUT /index.php/apps/calendar/calendars/<id>/journals/<uid>
* DELETE: DELETE /index.php/apps/calendar/calendars/<id>/journals/<uid>

TODOS ONLY:
* INDEX: GET /index.php/apps/calendar/calendars/<id>/todos
* SHOW: GET /index.php/apps/calendar/calendars/<id>/todos/<uid>
* CREATE: POST /index.php/apps/calendar/calendars/<id>/todos
* UPDATE: PUT /index.php/apps/calendar/calendars/<id>/todos/<uid>
* DELETE: DELETE /index.php/apps/calendar/calendars/<id>/todos/<uid>

Structure of data:
==================
Calendar:
--------
```json
{
  "displayname" : "Work",
  "calendarURI" : "local-work",
  "owner" : {
    "userid" : "developer42",
    "displayname" : "developer42"
  },
  "ctag" : 0,
  "url" : "https://owncloud/index.php/apps/calendar/calendars/local-work",
  "color" : "#000000",
  "order" : 0,
  "enabled" : true,
  "deleteAt" : null,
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

Objects:
--------
to be added soon