Each component's documentation page features an API section, which provides a table detailing the component's attributes, slots, methods, and styling properties.

API tables are generally self-explanatory if you're familiar with [custom elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements) and terminology common to UI frameworks like [React](https://reactjs.org/) and [Vue](https://vuejs.org/). If not, the basics are as follows.

## Attributes
Custom element attributes allow component users to specify the look and behavior of an instance of a component. Besides standard attributes (like `class`, `id`, `data-` attributes, etc.), there are two types of attributes:

* **Props** — "normal" props are static configuration options that component users (template authors, page builders, etc.) specify and are not changed by the component code, such as the `size` of a [Button](https://tcds.onrender.com/components/interface/button) or the `label` of a [Tab](https://tcds.onrender.com/components/interface/tabs).
* **State** — a component's internal state, a special kind of prop, is sometimes reflected as an attribute on the component's DOM element, such as whether a [Dialog](https://tcds.onrender.com/components/interface/dialog) is currently `open`. In these cases, the initial state of a component can be specified by its user by setting the corresponding attribute. However, the attribute may be overridden in response to internal state changes. The component's state can still then be programmatically manipulated by changing the attribute.

The "Attributes" section of a component's API table will specify whether an attribute is a prop or state. It will also specify the [value type](#attribute-types) expected, permitted values, and whether the attribute is required.

In almost all cases, each attribute corresponds to an internal property of the component instance's DOM object (e.g. `<tcds-dialog open>` == `Dialog.open`).

### Attribute value types
Technically, all HTML attribute values are either [strings](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Strings) or [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null).

Sometimes, a component's API will specify that an attribute needs to be of the type `number`, `boolean`, or `array`. In these cases, the attribute value itself will still be added as a string, but the value will need to be such that it can be type casted as the specified type by the component code.

* If `number` is specified, provide only a whole integer inside the string. For instance, the `timing` attribute of the [Carousel](https://tcds.onrender.com/components/carousel) component will be used as the auto-forwarding interval by parsing the value with [`parseInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt), transforming `timing="5"` into the number `5`.
* If `boolean` is specified, that means the attribute is a [boolean attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes#boolean_attributes) like in normal HTML. The presence of the attribute, while technically an empty string, implies `true`. The absence of the attribute, while technically `null`, implies `false`. (Note that the empty string can and should be omitted, e.g. `<tcds-dialog open>`.)
* If `array` is specified, that means that the attribute expects a space-separated list within the string value. So for example, the Tabs component's `variant="centered raised"` is convertable to the array `["centered", "raised"]`.

## Slots
Each custom element takes care of its own internal markup structure so that you don't have to. All you have to provide is the data, in the form of attributes and [slotted content](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_templates_and_slots).

The "Slots" section of each component's API table will specify what available slots there are, and how to mark them up. For instance, you provide the image, title, and description of a [Card](https://tcds.onrender.com/components/content/card) with the following slot names and elements:

```html
<tcds-card>
  <img slot="image" ...>
  <a slot="title" ...>...</a>
  <p slot="description">
    ...
  </p>
</tcds-card>
```

The component code will look for elements with those slot names, and automatically insert them into its internal markup structure (the [shadow DOM](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_shadow_DOM) in most cases).

In many cases, slots are unnamed, and the component simply reflects whatever is between its opening and closing tags. For instance, the Dialog component:

```html
<tcds-dialog>
  <p>This unnamed element is going to be inserted into the default slot.</p>
</tcds-dialog>
```

The paragraph in that case will simply be reflected inside the Dialog's content area.

In other cases, the default slot doesn't expect specific names, but specific child elements. For instance, the [Accordion](https://tcds.onrender.com/components/content/accordion) component's `tcds-accordion` element expects only `tcds-accordion-section` child elements, and will only render those.

```html
<tcds-accordion>
  <p>This is ignored.</p>

  <tcds-accordion-section>
    <p>This is rendered.</p>
  </tcds-accordion-section>
</tcds-accordion>
```

## Methods
Every instance of a custom element is a DOM object, and this object can be accessed in JavaScript. Some components will have public methods which allow you to programmatically control the component.

For example, the Dialog component has public `show` and `close` methods, which can be accessed directly from the node. The following example accesses a particular dialog, opens it, and then closes it after 3 seconds:

```html
<tcds-dialog id="some-dialog">...</tcds-dialog>
```

```js
window["some-dialog"].show();

setTimeout(function() {
  window["some-dialog"].close();
}, 3000);
```

Each API table will specify what methods are available and how to use them. If the method returns a value, its return type will also be specified.

## Styling
Most components use the shadow DOM to encapsulate styling, significantly limiting the component user's ability to customize a component's styling from the "outside". This is intentional, as it ensures all components look and function the same no matter the site or page they're used on.

In instances where component styles *should* be customizable by the component user, predetermined [custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/--*) will be exposed, which allow component users to make sanctioned style adjustments.

These custom properties will be documented on each component's page above the API table. They should be set inline via the `style` attribute on the component element. For instance, to set the slide size of the Carousel component:

```html
<tcds-carousel style="--tcds-carousel-side-slize: auto">
  ...
</tcds-carousel>
```

Some styles are set by props, like the Button's `size` prop. However, in these cases it is often multiple properties and sometimes multiple elements that are affected. For instance, the `size` prop, depending on its value, changes the `height`, `font-size`, and `padding` of the button element. Inlined custom properties are usually favored when it's just one style property being adjusted at a time, or when the value is literal (e.g. `200px` or `auto`) and not a custom ident (e.g. `large` or `small`).

The styling table lists the property name, as well as the expected syntax and default value. For information on how to understand property syntax in CSS, see [@property syntax - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@property/syntax) and [CSS data types - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Types).