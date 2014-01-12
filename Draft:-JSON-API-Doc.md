This is a draft! Things may be subject to change.
Interfaces:
===========
Calendar:
---------
* INDEX: GET /index.php/apps/calendar/calendars
* SHOW: GET /index.php/apps/calendar/calendars/_id_
* CREATE: POST /index.php/apps/calendar/calendars
* UPDATE: PUT /index.php/apps/calendar/calendars/_id_
* DELETE: DELETE /index.php/apps/calendar/calendars/_id_

Replace _id_ with a calendarURI like local-work.

Objects:
--------
ALL OBJECTS:
* INDEX: GET /index.php/apps/calendar/calendars/_id_/objects
* SHOW: GET /index.php/apps/calendar/calendars/_id_/objects/_uid_
* CREATE: POST /index.php/apps/calendar/calendars/_id_/objects
* UPDATE: PUT /index.php/apps/calendar/calendars/_id_/objects/_uid_
* DELETE: DELETE /index.php/apps/calendar/calendars/_id_/objects/_uid_

EVENTS ONLY:
* INDEX: GET /index.php/apps/calendar/calendars/_id_/events
* SHOW: GET /index.php/apps/calendar/calendars/_id_/events/_uid_
* CREATE: POST /index.php/apps/calendar/calendars/_id_/events
* UPDATE: PUT /index.php/apps/calendar/calendars/_id_/events/_uid_
* DELETE: DELETE /index.php/apps/calendar/calendars/_id_/events/_uid_

JOURNALS ONLY:
* INDEX: GET /index.php/apps/calendar/calendars/_id_/journals
* SHOW: GET /index.php/apps/calendar/calendars/_id_/journals/_uid_
* CREATE: POST /index.php/apps/calendar/calendars/_id_/journals
* UPDATE: PUT /index.php/apps/calendar/calendars/_id_/journals/_uid_
* DELETE: DELETE /index.php/apps/calendar/calendars/_id_/journals/_uid_

TODOS ONLY:
* INDEX: GET /index.php/apps/calendar/calendars/_id_/todos
* SHOW: GET /index.php/apps/calendar/calendars/_id_/todos/_uid_
* CREATE: POST /index.php/apps/calendar/calendars/_id_/todos
* UPDATE: PUT /index.php/apps/calendar/calendars/_id_/todos/_uid_
* DELETE: DELETE /index.php/apps/calendar/calendars/_id_/todos/_uid_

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
to change:

* replace timezone block with a json representation of a [VTimeZone](http://www.kanzaki.com/docs/ical/vtimezone.html) block
* keep or remove deleteAt property - to be discussed 

Objects:
--------
to be added soon