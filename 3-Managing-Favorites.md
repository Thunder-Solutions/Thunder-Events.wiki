# Managing Favorites

One thing event attendees tend to do is focus on a very specific set of events.  That's why it's important to add a "favorites" feature which stores a select few events in an isolated section away from the chaos of the main schedule.

## Defaults

By default, the "add favorite", "remove favorite", and "view all favorites" buttons all work out-of-the-box.  They utilize the browser's local storage to track events the user has marked as a favorite.  This may be all the more you need, since most attendees will be using a mobile device to keep tabs on the schedule.  That being said, there's a clear limitation involved, crossing the boundary between different devices.  Sometimes, you may want to store favorites with a particular user's data.

## Custom Actions

With the ThunderEvents package, you can pass your own async functions for adding and removing favorites.  When you do so, it replaces the default functionality entirely, and you will be left in charge of managing the data yourself.

```js
ThunderEvents.init(async () => {
  return {
    guide: {
      /* ... snip ... */
    },
    addFavorite: async eventData => {
      // call some external API to save the `eventData`
    },
    removeFavorite: async eventData => {
      // call some external API to remove the `eventData`
    },
    getFavorites: async () => {
      // call some external API to get the list of all favorite events
    },
  }
})
```

## Manually Calling Actions

Sometimes you may want an external user interaction to trigger an addition or removal to the favorites.  Simply call them as methods on the main exported object.
```js
ThunderEvents.addFavorite()
ThunderEvents.removeFavorite()
ThunderEvents.getFavorites()
```


