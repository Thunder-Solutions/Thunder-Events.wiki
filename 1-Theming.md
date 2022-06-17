# Theming

The provided custom element is theme-able to suit each project's individual design.

## Variables

As briefly stated in the set-up information, there are various CSS properties which can be overridden.

```css
/* general fonts */
--font: inherit;
--font-secondary: var(--font);
--font-size: 1rem; /* This sizes everything relatively */

/* specific fonts */
--font-header: var(--font);
--font-content: var(--font-secondary);
--font-column-header: var(--font-header);
--font-row-header: var(--font-header);

/* general colors */
--color-primary: lightsteelblue;
--color-primary-contrast: black;
--color-secondary: steelblue;
--color-secondary-contrast: white;
--color-tertiary: midnightblue;
--color-tertiary-contrast: white;

/* specific colors */
--color-background: var(--color-tertiary);
--color-foreground: var(--color-tertiary-contrast);
--color-cell: var(--color-primary);
--color-empty: transparent;
--color-content: var(--color-primary-contrast);
--color-header: var(--color-secondary);
--color-header-content: var(--color-secondary-contrast);
--color-column-header: var(--color-header);
--color-column-header-content: var(--color-header-content);
--color-row-header: var(--color-header);
--color-row-header-content: var(--color-header-content);
--color-corner: var(--color-header);
--color-corner-content: var(--color-header-content);
```

These overrides should be applied directly to the custom element.

```html
<program-guide class="my-program-guide"></program-guide>
```
```css
@import url('https://fonts.googleapis.com/css2?family=Fredoka:wght@300;400;600&display=swap');

.my-program-guide{
  --font: Fredoka, sans-serif;
  --color-primary: #a6b8c5;
  --color-secondary: #474655;
  --color-tertiary: #242126;
}
```

## Custom Stylesheet

If you'd rather start completely from scratch, there's an option to pass an entirely new stylesheet to replace the default one.  All of these styles will be encapsulated in the Shadow DOM from within the component.  For example, in JSX:
```jsx
<program-guide data-css={stylesheet}></program-guide>
```
BEWARE: Some styles are important to make some features behave expectedly.  You'll need to be aware of these cases before overriding all the styles.  **We'll soon move these crucial styles to one place so they cannot be overridden.