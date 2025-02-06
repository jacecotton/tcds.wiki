Most of our components are [custom elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements), and most of these use the [shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow). **Web Components** refers collectively to these and other related APIs.

* For more information on Web Components generally, see [Web Components - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)
* For best practices for authoring custom elements, see [Custom Element Best Practices - web.dev](https://web.dev/articles/custom-elements-best-practices)

The Design System provides some utilities to cover functional gaps in creating custom elements.

## Declarative templating
Import and use the `declarative` [class mixin](https://justinfagnani.com/2015/12/21/real-mixins-with-javascript-classes/) to be able to define your shadow DOM markup in a `template` property, and trigger (re-)renders with `requestUpdate`. (This only works for [elements that can have a shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow#elements_you_can_attach_a_shadow_to).)

```js
import {declarative} from "../utilities/index.js";

class ClickCounter extends declarative(HTMLElement) {
  constructor() {
    super();
    this.attachShadow({mode: "open"});
  }

  get template() {
    return `
      <button>Clicked 0 times</button>
    `;
  }

  connectedCallback() {
    // Make first render.
    this.requestUpdate();
  }
}

customElements.define("click-counter", ClickCounter);
```

<details>
  <summary>Tagged template literals</summary>

The Design System provides an `html` utility for creating tagged template literals. Combined with an editor extension like [lit-html](https://marketplace.visualstudio.com/items?itemName=bierner.lit-html) for VS Code, this provides HTML syntax highlighting for your templates.

Because it converts your string to an array and then `join`s them, it also allows you to `map` over items without `join`ing them at the end yourself.

With tagged templates:

```js
import {declarative, html} from "../utilities/index.js";

class FruitList extends declarative(HTMLElement) {
  fruits = ["apple", "banana", "coconut"];

  constructor() {
    ...
  }

  get template() {
    return html`
      <h3>Fruits</h3>
      <ul>
        ${this.fruits.map(fruit => html`<li>${fruit}</li>`)}
      </ul>
    `;
  }
}
```

Versus without tagged templates:

```js
...

class FruitList extends declarative(HTMLElement) {
  fruits = ["apple", "banana", "coconut"];

  constructor() {
    ...
  }

  get template() {
    return `
      <h3>Fruits</h3>
      <ul>
        ${this.fruits.map(fruit => `<li>${fruit}</li>`).join("")}
      </ul>
    `;
  }
}
```
</details>

## Reactivity
`requestUpdate` will trigger a re-evaluation of the `template` and re-apply it to the shadow root. So, you can interpolate data (strings, data coerce-able to strings, and expressions that evaluate to strings) inside the template, and then make any relevant data reactive by calling `requestUpdate` when that data changes (using setters, proxies, network responses, etc.)

```js
class ClickCounter extends declarative(HTMLElement) {
  constructor() {
    ...
  }

  get template() {
    // Bind the count property to the template, and call a `clickHandler` method
    // on click.
    return html`
      <button onclick="this.getRootNode().host.clickHandler()">
        Clicked ${this.count} times
      </button>
    `;
  }

  connectedCallback() {
    ...
  }

  clickHandler() {
    // Update the state when the button is clicked.
    this.count++;
  }

  #count = 0;

  get count() {
    return this.#count;
  }

  set count(value) {
    this.#count = value;
    // Re-render when count is changed.
    this.requestUpdate();
  }
}

customElements.define("click-counter", ClickCounter);
```

<details>
  <summary>Performance notes</summary>

> * Back-to-back `requestUpdate` calls (those made within a single [animation frame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)) will be debounced and batched for efficiency.
> * When `requestUpdate` is called, it will compare the re-evaluated `template` against the live shadow DOM and only update detected changes.
</details>

But remember, a best practice is to [reflect internal properties to the DOM and vice versa](https://web.dev/articles/custom-elements-best-practices#aim-to-keep-primitive-data-attributes-and-properties-in-sync,-reflecting-from-property-to-attribute,-and-vice-versa.). Property getters should read from the element's respective attributes, and setters should set/toggle attributes. Thus, `requestUpdate` should be called primarily, if not only, in `attributeChangedCallback` (which runs any time an attribute specified in `observedAttributes` is changed).

```js
class ClickCounter extends declarative(HTMLElement) {
  static observedAttributes = ["count"];

  constructor() {
    ...
  }

  get template() {
    // Bind the count property to the template, and call a `clickHandler` method
    // on click.
    return html`
      <button onclick="this.getRootNode().host.clickHandler()">
        Clicked ${this.count} times
      </button>
    `;
  }

  connectedCallback() {
    ...
  }

  attributeChangedCallback() {
    this.requestUpdate();
  }

  clickHandler() {
    // Update the state when the button is clicked. Note that no mind is paid
    // here to the markup or render cycle — all we need to worry about is
    // associating a user action with a piece of state.
    this.count++;
  }

  get count() {
    return this.hasAttribute("count") ? Number(this.getAttribute("count")) : 0;
  }

  set count(value) {
    this.setAttribute("count", String(value));
  }
}

customElements.define("click-counter", ClickCounter);
```

(You probably wouldn't need to actually reflect `count` in the real world, since `count` is explicitly tracking a specific user action, but we did for demonstration purposes.)

#### Component lifecycle
`mountedCallback` and `updatedCallback` hooks are available for performing *imperative* operations that cannot be expressed declaratively in the template (such as DOM manipulation).

```js
class ClickCounter extends declarative(HTMLElement) {
  mountedCallback() {
    // Called after first render.
  }

  updatedCallback() {
    // Called after every render.
  }
}
```

> **Tip:**
>
> Any object passed to a `requestUpdate` call will be passed through to `updatedCallback` (batched `requestUpdate` calls will merge the objects passed to each).
>
> ```js
> set prop(value) {
>   const old = this.#prop;
>   this.#prop = value;
>   this.requestUpdate({prop: old});
> }
>
> ...
>
> updatedCallback(old) {
>   if("prop" in old) {
>     console.log(`prop changed from ${old.prop} to ${this.prop}`);
>   }
> }
> ```

## Styling
You can embed inline styles in the template.

```js
class SomeComponent extends declarative(HTMLElement) {
  constructor() {
    ...
  }

  get template() {
    return html`
      <style>
        :host {
          ...
        }
      </style>

      ...
    `;
  }
}
```

Or, you could use the [Constructable StyleSheets API](https://web.dev/articles/constructable-stylesheets), which provides for programmatic control over the stylesheet, as well as separation from the shadow DOM template.

Natively, this can be achieved by writing the CSS in a local property and instantiating a `CSSStyleSheet` manually:

```js
class SomeComponent extends HTMLElement {
  styles = `
    :host {
      ...
    }
  `;

  constructor() {
    super();
    this.attachShadow({mode: "open"});

    const styles = new CSSStyleSheet();
    styles.replaceSync(this.styles);
    this.shadowRoot.adoptedStyleSheets = [styles];
  }
}
```

For convenience, we use [`constructable-style-loader`](https://github.com/alextech/constructable-style-loader) to separate the CSS into its own file and import it to the script file, ready for adoption. This is optional.

```js
import styles from "./styles.css";

class SomeComponent extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({mode: "open"});
    this.shadowRoot.adoptedStyleSheets = [styles];
  }
}
```

Remember that shadow DOM styles are encapsulated, so by default, it will share no styles with the rest of the Design System or website. Since you cannot adopt an external stylesheet to the `shadowRoot`, we provide a convenient utility to bring in the shared Design System stylesheet to your component's shadow DOM. Simply prepend an `importSharedStyles` reference to your `declarative` element's `template`:

```js
import {declarative, importSharedStyles} from "../utilities/index.js";

class SomeComponent extends declarative(HTMLElement) {
  get template() {
    return importSharedStyles() + html`
      ...
    `;
  }
}
```

<details>
  <summary>Technical information</summary>

`importSharedStyles` looks for a stylesheet in the outer document with a `[title]` of `tcds`. If it finds one, it will create inline `<style>` tags and `@import` the stylesheet, using the path defined in the `[href]` of the `<link>`. If it doesn't find one, as a last resort it will pull a copy from a CDN (via unpkg). This is considerably slower, however, so always ensure that a `[title="tcds"]` attribute is present in the `<link>` reference to the Design System's main stylesheet when you use it in your project.
</details>

### Lazy loading dynamic properties
If a component user attempts to set a property before a component definition has been loaded, then that property's getter or setter won't intercede.

Best practice is to refresh all dynamic properties (by deleting and re-setting them) on `connectedCallback`. We provide a convenient utility for doing so called `refreshProperties`:

```js
import {refreshProperties} from "../utilities/index.js";

class SomeComponent extends HTMLElement {
  get someProperty() { ... }
  set someProperty() { ... }

  connectedCallback() {
    refreshProperties.apply(this, ["someProperty"]);
  }
}
```