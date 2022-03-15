# Customizing The Program Guide

Although the only required field is `guide.events`, and the component is smart enough to derive all the necessary information from that, there are options to help make your program guide just a little bit better for your users.

## Locations

By default, ThunderEvents will list the various locations from your provided list of events, but if you'd prefer to have them in a particular order, you may specify your location names under `guide.locations`.  They will appear first in the list, in the order you provide, and any extra locations you may have forgotten to list will be picked up by ThunderEvents automatically.

NOTE: Check for consistent spelling and capitalization to avoid duplicate locations.

```js
{
  guide: {
    locations: [
      'Main Events',
      'Panel 1',
      'Panel 2',
      'Panel 3',
    ],
    events: [
      /* ... snip ... */
    ],
  }
}
```

## Roll-Over Time

Most of the time, when you have a late-night event, you don't want your Saturday schedule to end at midnight, nor do you want your Sunday schedule to reflect a couple hours from the night before.  With ThunderEvents, you may specify this cut-off by using the `guide.rollOverTime` field.  For example, when it's set to `'2:00 AM'`, each day's schedule will not end until 2:00 AM the following day.  Unless of course, there are no more events happening during that time.

The `guide.rollOverTime` field expects a string conforming to HH:mm AM/PM for 12-hour times or HH:mm for 24-hour times.

```js
{
  guide: {
    rollOverTime: '2:00 AM',
    events: [
      /* ... snip ... */
    ],
  }
}
```

## Floor Plan

It's also possible to allow your venue's floor plan to be available in the same place as your schedule.  In fact, it's also possible to set it up in such a way that it becomes interactive, making each area clickable and even marking parts of the map when navigating around.  To enable this feature, use the `guide.floorPlan` field.

This one requires a few subfields.  Make sure your venue has a name in the `title` field, point to your image file's URL in the `imgSrc` field, and specify the original dimensions with `dimensions.height` and `dimensions.width`.

```js
{
  guide: {
    floorPlan: {
      title: 'Demo Inn',
      imgSrc: '/venue.jpg',
      dimensions: {
        height: 600,
        width: 800,
      },
    },
    events: [
      /* ... snip ... */
    ],
  },
}
```
Going further with this concept, there are some additional features that come along with adding one more field, `clickableAreas`, which takes an array of objects whose properties mostly correlate with a typical [`<area>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/area) tag within an [image map](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/map).  Read below the example for more information about these fields.
```js
{
  guide: {
    floorPlan: {
      title: 'Demo Inn',
      imgSrc: '/venue.jpg',
      dimensions: {
        height: 600,
        width: 800,
      },
      clickableAreas: [
        {
          location: 'Main Events',
          shape: 'rect',
          coords: [13, 355, 400, 650],
          href: '#View-Location-Main-Events',
          alt: 'Main Events'
        },
        {
          location: "Panel 1",
          shape: 'rect',
          coords: [13, 1012, 152, 1118],
          href: '#View-Location-Panel-1',
          alt: 'Panel 1'
        },
        /* ... snip ... */
      ],
    },
    events: [
      /* ... snip ... */
    ],
  },
}
```
 - location: This is for associating with the location names on the schedule headers which, when clicked, lead the user to the floor plan with a marker over the corresponding area.
 - shape: The `shape` attribute on the `<area>` element.
 - coords: An array of numbers which are used for calculations and then converted to the `coords` attribute on the `<area>` element.
 - href: The `href` attribute on the `<area>` element -- If a hash is used with the prefix "View-Location-", where the suffix is the location name with hyphens instead of spaces, then the link will navigate the user back to the main schedule with the corresponding column highlighted.
 - alt: The `alt` attribute on the `<area>` element.