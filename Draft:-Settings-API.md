Available settings:
===================

There are 3 different keys:
-------------------------------------
- view
- time-format
- first day of week

View:
------
Get current view:
```GET /getView```

Set a new view
```GET /setView/{newView}```

```{newView}``` can be any non-empty string. We might add a better validation in the future.

Default is ```month```

time-format
-----------
Get time-format:
```GET /getTimeFormat```

```GET /setTimeFormat/{timeFormat}```

```{timeFormat}``` can be:
- ```ampm``` for the 12-hour format
- ```24``` for the 24-hour format

Default is ```24```

first day of week
-----------------
Get time-format:
```GET /getFirstDay```

```GET /setFirstDay/{firstDay}```

```{firstDay}``` can be:
- ```sa``` for saturday
- ```su``` for sunday
- ```mo``` for monday

Default is ```mo```