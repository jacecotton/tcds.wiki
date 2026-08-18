Elements in the Design System use **semantic variables** for colors, based on our [color tokens](/jacecotton/tcds/blob/merge/src/tokens/color/color.json). The value of these variables are dynamic, changing based on the current **theme**. The semantic tokens include:

* `background` — background color of large sections
* `surface` — background color of surfaces, like cards or tiles
* `text`
  * `primary` — primary text like headings and body copy
  * `secondary` — secondary text like captions and section paragraphs
  * `muted` — muted text like eyebrows or deselected UI labels
* `accent` — highlighted elements (typically the brand color, used for CTAs, links, decorative borders, etc.)

Themes are opted into with `[data-theme]` attributes. The available themes are:

* `default` — white background, black text
* `alternate` — gray background, black text
* `dark` — navy background, white text
* `accent` — red background, white text

These map non-theme-specific variables to theme-specific variables, like so:

```css
[data-theme=alternate] {
  --tcds-color-theme-background: var(--tcds-color-theme-alternate-background);
  ...
}

...
```

That way, if a component uses:

```css
.some-component {
  background-color: var(--tcds-color-theme-background);
}
```

It will adapt to its parent's (or its own) `[data-theme]` attribute.