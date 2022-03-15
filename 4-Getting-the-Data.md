# Getting the Data

After you've initialized your data, you may be wondering how you can get data back out in the way that ThunderEvents automatically derives information.  Although it may be most convenient for you to rely on our pre-built components, you can still use the following async methods to return all the data for your own custom solutions.

## getEvents

This one is as straightforward as it gets - it returns the same events data you fed in with `ThunderEvents.init()`.
```js
const events = await ThunderEvents.getEvents()
```

## getLocations

Even if you did not provide the `guide.locations` field in `ThunderEvents.init()`, this will still return all the unique locations derived from the events.
```js
const locations = await ThunderEvents.getLocations()
```

## getTimes

This returns some more complex information about the times provided in your `guide.events` field.
 - interval
    - This may be one of 15, 30, or 60.  The interval is the lowest number of minutes between any of the times, from the provided events.
 - days
    - This is an object with date strings as keys, and arrays of date objects as values.  These are NOT the beginning and end times of the events, but rather every time at the aforementioned interval between the earliest event of the day and the latest event of the day.  This is used internally to populate the time headers on the schedule component.  Note that the `rollOverTime` field may impact which list these dates are added to.
```js
const { interval, days } = await ThunderEvents.getTimes()
```

## getFloorPlan

This again returns the floor plan as it was provided to `ThunderEvents.init()`

```js
const floorPlan = await ThunderEvents.getFloorPlan()
```