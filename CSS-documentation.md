CSS is written primarily two ways: [shared CSS](#shared-css)—written in Sass, globally scoped, and applied to the surface DOM—and [constructed CSS](#constructed-css)—written in JavaScript and scoped to a custom element's shadow DOM.

## Shared CSS
Shared CSS is written with Sass using the SCSS syntax. SCSS files are kept in their relevant module folders, colocated with other relevant code (JS, Twig, etc.) They are then all imported from the `index.scss` file at root.

This compiled stylesheet is then added to the document with a `title="tcds"` attribute, which allows custom element shadow DOMs to identify it and import it into their scope.

There are three primary stylesheet types: `props`, `globals`, and `utilities`.

`props` files strictly contain custom properties (all namespaced with `--tcds` to avoid conflicts with downstream websites). They are typically generated from JSON files, as they are mostly thought of as configuration (color values, sizing values, font values, etc.) With rare exception, they are always `:root`-scoped.

`globals` files contain basic style rules for bare HTML tag selectors (i.e. no class or ID selectors, etc.), and thus contain **side effects**. We try to minimize these styles to avoid conflicts with downstream websites. We segregate these rulesets into separate files because of this risk. We don't use a reset stylesheet, but some styles often found in reset files are found instead in `globals` stylesheets.

`utilities` files contain functional classes, such as for font sizes or background colors. They are **opt-in effects** and thus have the highest specificity (imported last, each declaration marked with `!important`). They are not namespaced, as we do not want to have competing design choices if they are explicitly opted into on downstream websites.

## Constructed CSS
Constructed CSS is written in JavaScript using the [Constructable StyleSheets API](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleSheet). They are written as internal properties of custom element classes, and then adopted into their `shadowRoot`.

For convenience, we use [`constructable-style-loader`](https://github.com/alextech/constructable-style-loader) to allow us to write the CSS in a separate file (typically just called `style.css`, colocated with the respective JavaScript file), and then `import` it as an object that we can adopt.

This CSS is scoped to the element's shadow root, and has no awareness of the shared CSS. Shared CSS can still be applied to the element's shadow DOM (via `importSharedStyles`), but only post-compilation. It has no access to any Sass utilities.