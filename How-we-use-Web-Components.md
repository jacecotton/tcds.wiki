Most of our components are [custom elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements), and most of these use the [shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow). **Web Components** refers collectively to these and other related APIs.

* For more information on Web Components generally, see [Web Components - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)
* For best practices for authoring custom elements, see [Custom Element Best Practices - web.dev](https://web.dev/articles/custom-elements-best-practices)

This page documents utilities the Design System provides to cover functional gaps in creating custom elements, as well as other helpful tips. For how we design custom elements, see [[How to design custom elements]].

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

Without tagged templates:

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

### Reactivity
`requestUpdate` will trigger a re-evaluation of the `template` and re-apply it to the shadow root. So, you can interpolate data (strings and data coercible to strings) inside the template, and then make any relevant data reactive by calling `requestUpdate` when that data changes or should be refreshed (e.g. inside setters, proxies, event listeners, lifecycle callbacks, etc.)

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

> * After the first render, back-to-back `requestUpdate` calls (those made within a single [animation frame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)) will be debounced and batched for efficiency.
> * When `requestUpdate` is called, it will compare the re-evaluated `template` against the live shadow DOM and only update detected changes using [`lit-html`](https://github.com/lit/lit/blob/main/packages/lit-html/src/lit-html.ts) for DOM reconciliation.
</details>

But remember, a best practice is to [reflect internal properties to the DOM and vice versa](https://web.dev/articles/custom-elements-best-practices#aim-to-keep-primitive-data-attributes-and-properties-in-sync,-reflecting-from-property-to-attribute,-and-vice-versa.). Property getters should read from the element's respective attributes, and setters should set/toggle attributes. Thus, other than in `connectedCallback` for the first render, `requestUpdate` should be called primarily, if not only, in `attributeChangedCallback` (which runs any time an attribute specified in `observedAttributes` is changed).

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

(You probably wouldn't need to actually reflect `count` in the real world—this is just for demonstration purposes.)

#### Component lifecycle
`mountedCallback` and `updatedCallback` hooks are available for performing imperative operations that cannot be expressed declaratively in the template (such as DOM manipulation).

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

Similar to `isConnected`, there is also an `isMounted` boolean corresponding to `mountedCallback`.

Similar to the `whenDefined` promise, there is also a `whenMounted` promise corresponding to `mountedCallback`. Rather than using this on `customElements`, this is a property of all custom element instances (e.g. `await document.querySelector("custom-element").whenMounted().then(() => console.log("Component has completed first render"));`.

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

Or, you could use [Constructable Stylesheets](https://web.dev/articles/constructable-stylesheets), which provides for programmatic control over the stylesheet, as well as separation from the shadow DOM template.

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

For convenience, we use [`constructable-style-loader`](https://github.com/alextech/constructable-style-loader) to separate the CSS into its own file and import it to the script file, ready for adoption. This is optional, and only used in the absence of sufficient [browser support for ES import attributes](https://caniuse.com/?search=import%20attributes).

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

Remember that shadow DOM styles are encapsulated, so by default, it will share no styles with the rest of the Design System or website, in or out. To adopt the Design System's base stylesheet into your shadow root, you can import `baseStyles` from our utilities, which is a `CSSStyleSheet` instance. Import this and then adopt it like normal.

```js
import {baseStyles} from "../utilities/index.js";
import localStyles from "./styles.css";

class SomeComponent extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({mode: "open"});
    this.shadowRoot.adoptedStyleSheets = [baseStyles, localStyles];
  }
}
```

<details>
<summary>Troubleshooting</summary>

> **If `baseStyles` doesn't seem to be applying to your shadow DOM**, make sure the base stylesheet reference in the `head` of your document has a `[title=tcds]` attribute.

> **If you're compiling the Design System yourself and updates are not reflecting**, invalidate the site cache to get a new cache token, which the `baseStyles` script uses to store the serialized stylesheet in `localStorage`. If you're not using cache tokens, manually adjust the `styleSheetVersion` constant in `baseStyles.js`.
</details>

## Timing gotchas
### Lazy loading dynamic properties
If a component user attempts to set a property before a component definition has been loaded, then that property's getter or setter won't intercede.

A best practice is to refresh all dynamic properties (by deleting and re-setting them) in `connectedCallback`. We provide a convenient utility for doing so called `refreshProperties`.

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

### Parent/child component dependencies
If your component depends on a child or parent component, such as by reading its DOM or properties, you will likely run into issues.

The first time a component is rendered with `requestUpdate`, the update process will be triggered immediately (instead of being debounced via `requestAnimationFrame` in order to batch back-to-back update requests). To further optimize performance, this first render skips the normal DOM diffing process, instead bulk-applying the template via `innerHTML`. This means your dependent component may complete its first render before any dependencies have been upgraded or even loaded in the DOM.

To best handle this, asynchronously call your first `requestUpdate`, awaiting something like your dependency's `whenDefined` promise.

```js
class SomeComponent extends declarative(HTMLElement) {
  constructor() {
    ...
  }

  async connectedCallback() {
    await customElements.whenDefined("parent-component").then(() => {
      this.requestUpdate();
    });
  }
}
```

Or if you have multiple dependencies:

```js
class SomeComponent extends declarative(HTMLElement) {
  constructor() {
    ...
  }

  async connectedCallback() {
    await Promise.all(
      ["parent-component", "child-component"].map((element) => {
        return customElements.whenDefined(element)
      })
    ).then(() => {
      this.requestUpdate();
    });
  }
}
```

Generally, waiting for the definition to load is sufficient, but for extreme cases, the `declarative` mixin provides a `whenMounted` promise which resolves at the same time `mountedCallback` is invoked (see [&sect; Component lifecycle](#component-lifecycle)). This ensures not only that your dependency component's surface DOM and properties are available, but that it has rendered at least once.

```js
class SomeComponent extends declarative(HTMLElement) {
  constructor() {
    ...
  }

  async connectedCallback() {
    // This would probably only be useful in a context where `some-component`
    // is used inside the shadow DOM of e.g. `parent-component`, so we're
    // awaiting `whenMounted`'s resolution on the current root node's host
    // element. But you can await `whenMounted` of any custom element that
    // uses `declarative`.
    await this.getRootNode().host.whenMounted().then(() => {
      this.requestUpdate();
    });
  }
}
```