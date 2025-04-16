**First read [[How we use Web Components]] and [[How to read component API tables]]**

When creating new custom elements for the Design System, specifically from an API design perspective, there are some best practices to keep in mind.

## Principles
### Progressive enhancement
Your custom elements should work without JavaScript. "Work" does not mean having an identical experience, but rather still presenting meaningful and semantically marked-up content.

You do this by expecting the user to provide semantic markup with server-rendered content in the surface DOM. The sole remit of a custom element is to then create the "ideal" experience inside a tucked-away [shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM) with additional interactivity and structural minutiae, [slotting in](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_templates_and_slots) the content and its semantics from the surface.

If your component lacks interactivity and can be created with simple, flat markup, it probably doesn't need to be a custom element.

### Separation of concerns
As alluded to above, a component's script should primarily be concerned with using the shadow DOM for its internal implementation details only, avoiding secondary effects in the surface DOM. In addition to the strong encapsulation leveraged, this also creates a clear logical separation between content and semantics vs. interactivity and structure.

Consequently, avoid expecting the component user/server to provide skeletal markup that the script then hooks into to create its interactive features, or that the stylesheet uses for the upgraded visual experience. Reciprocally, don't pollute the surface DOM with side effects from the script. Theoretically, component users should have no awareness or cause to care about what's going on in the shadow DOM, nor have to worry about unknown changes to their side of the DOM caused simply by executing your script.

In this vein, design your component APIs to clearly separate what is a static user setting (i.e. a prop, e.g. the `size` of a Button), versus what is dynamic state (e.g. whether a Carousel is `playing` or a Dialog is `open`). Internal state can be reflected in the surface, but only on the host element itself (e.g. `<tcds-dialog>`, not any of its children, siblings, or parents). State attributes are the only thing that should be changeable by the script—static props should not.

## Standards
### API elegance and familiarity
Your API (attributes, public properties and methods, events, and CSS custom properties) should be concise, descriptive, and predictable.

Component behavior should be resilient and fault-tolerant. It should work in a variety of contexts, and ideally should be composable with other components where it would make sense. At the same time, components should be consistent and predictable.

Try to ascertain conventions common across built-in HTML elements, especially interactive "widgets" like the [`details`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details) and [`video` elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/video). Replicate these conventions in your API design as appropriate. For example, because `details` can be expanded with the `open` boolean attribute, so can sections in the [Accordion](https://tcds.onrender.com/components/accordion) component (rather than using something like a `selected` boolean attribute or a `state="open"` attribute).

```html
<tcds-accordion>
  <tcds-accordion-section open>
    <h2 slot="title">This is an open accordion</h2>
    <p>...</p>
  </tcds-accordion-section>
</tcds-accordion>
```

Other examples would be the Accordion's `multiple` attribute (borrowed from `select`) or the [Carousel](https://tcds.onrender.com/components/carousel)'s `playing` event (borrowed from `video`).

At the same time, ensure you don't create accidental collisions. In the case of the `open` attribute, this is not a risk, because even though it's already in use by a built-in HTML element, it's not a global attribute. In other cases, however, guard against imparting unintended semantics.