# Set Up

Use NPM to install the package.
```
npm i @thundersolutions/events
```
Then the default export becomes available like so.
```js
import ThunderEvents from '@thundersolutions/events'
```

## Initializing

ThunderEvents is built to be compatible with any project, as long as you provide the data object in the shape it expects.  To do so, pass an async function as an argument to `ThunderEvents.init()`.
```js
ThunderEvents.init(async () => {
  const response = await fetch('/getDemoEvent')
  const data = await response.json()
  return {
    guide: {
      events: data.events.map(event => ({
        name: event.title,
        location: event.room,
        start: new Date(event.startTime),
        end: new Date(event.endTime),
        description: event.desc,
        host: event.hostedBy,
        category: event.label,
      })),
    }
  }
})
```
Seen above, the data is being mapped to the expected structure.  The only required field is `guide.events`, however there are multiple others that keep adding more power to your easy built-in schedule.

## Native Web Component

We provide the class, but you must define the custom element yourself.  This ensures that you retain control of your own naming convention to prevent conflicts.  The `<program-guide>` native web component is available in `ThunderEvents.Components.ProgramGuideNative`.
```js
customElements.define('program-guide', ThunderEvents.Components.ProgramGuideNative)
```
Next, simply add the component wherever it makes sense in your HTML.
```html
<program-guide></program-guide>
```

As far as theming goes, there are plenty of custom css properties which can be overridden, but here are a few basic ones to get started.
```css
/* general fonts */
--font: inherit;
--font-secondary: var(--font);

/* general colors */
--color-primary: lightsteelblue;
--color-primary-contrast: black;
--color-secondary: steelblue;
--color-secondary-contrast: white;
--color-tertiary: midnightblue;
--color-tertiary-contrast: white;
```
If you'd rather start completely from scratch, there's an option to pass an entirely new stylesheet to replace it.  Remember that all of these styles will be encapsulated in the Shadow DOM from within the component.  For example, in JSX:
```jsx
<program-guide data-css={stylesheet}></program-guide>
```
BEWARE: Some styles are important to make some features behave expectedly.  You'll need to be aware of these cases before overriding all the styles.  **We'll soon move these crucial styles to one place so they cannot be overridden.