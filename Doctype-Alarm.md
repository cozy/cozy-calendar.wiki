[Current model definition](https://github.com/cozy/cozy-calendar/blob/master/server/models/alarm.coffee)

November 2014 version :

```coffeescript
module.exports = Alarm = americano.getModel 'Alarm',
    action : type : String, default: 'DISPLAY'
    trigg : type : String
    description : type : String
    timezone : type : String
    rrule : type : String # recurring rule.
    tags : type : (x) -> x # DAMN IT JUGGLING
    related : type : String, default: null
```
* action: One of DISPLAY, EMAIL, BOTH. Email may send to cozy's user email address, found in User doctype.
* trigg: Datetime in iso8601 format (_toISOString()_). 
* timezone: unsued.
* rrule: unused.


# Alarm should be interpreted as VTODO + VALARM iCal objects.
# with DTSTART <-> trigg ; DURATION = 0 ; TRIGGER = 0 .