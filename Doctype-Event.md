[Current model definition](https://github.com/cozy/cozy-calendar/blob/master/server/models/event.coffee)

November 2014 version :

```coffeescript
module.exports = Event = americano.getModel 'Event',
    start       : type : String
    end         : type : String
    place       : type : String
    details     : type : String
    description : type : String
    rrule       : type : String
    tags        : type : (x) -> x # DAMN IT JUGGLING
    attendees   : type : [Object]
    related     : type : String, default: null
    timezone    : type : String
    alarms      : type : [Object]

# 'start' and 'end' use those format, 
# According to allDay or rrules.
Event.dateFormat = 'YYYY-MM-DD'
Event.ambiguousDTFormat = 'YYYY-MM-DD[T]HH:mm:00.000'
Event.utcDTFormat = 'YYYY-MM-DD[T]HH:mm:00.000Z'

# Handle only unique units strings.
Event.alarmTriggRegex = /(\+?|-)PT?(\d+)(W|D|H|M|S)/
```

## DateTimes formats

`start` and `end` can have three formats defined by `Event.dateFormat, Event.ambiguousDTFormat and Event.utcDTFormat`, but they are always paired. The format use momentjs convention.

* Event.utcDTFormat (which is the toISOString format) is used for punctual events (see [Ponctual event](Generalities-about-calendar-components,-iCal-and-date-handling-in-js#1-ponctual-event)).
* Event.ambiguousDTFormat is used for recurring events (see [Recurring event](Generalities-about-calendar-components,-iCal-and-date-handling-in-js#2-recurring-event)) and needs the `timezone` fieldin _America/New_York_ (Olson ?) format.
* Event.dateFormat is used for allDay events (see [Allday event](Generalities-about-calendar-components,-iCal-and-date-handling-in-js#3-allday-event))

## Event type discrimination

* An Event is a recurrent event if and only if `rrule` is non empty.
* An Event is an allday event if and only if `start.length` is 10.

## Alarms
`alarms` is the list of reminders associated to this event. Each object of the list use the same model :
* action : One of DISPLAY, EMAIL, BOTH.
* trigg : when to fire the reminder. A iCal duration string [see iCal duration standard](http://www.kanzaki.com/docs/ical/duration.html).

The goal is to maintain this model close to the [alarm doctype](Doctype-Alarm).