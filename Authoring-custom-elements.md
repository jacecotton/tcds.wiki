The following governs the creation of custom elements, including designing respective APIs for them.

## Rules
1. Look to built-in HTML elements for inspiration. Attempt to ascertain common conventions to create familiarity when using your custom elements. For instance, `<details open>` is how to create an expanded `details` element. So for accordions, we use `<tcds-accordion-section open>` instead of `<tcds-accordion-section is-open>` or `<tcds-accordion-section state="open">`, etc.
1. Shadow DOM should not be responsible for basic, contentful, semantic markup. This should be provided in the surface DOM. The shadow DOM then adds structural, functional markup that is only applicable to a JavaScript-powered experience. If the custom element opening and closing tags were to be removed, the remaining content should still make sense as a basic experience.
1. Custom elements do not manipulate or add to surface DOM. All JavaScript-dependent markup is sequestered to the shadow DOM, using surface DOM to inform shadow content via slots.
1. Component state is reflected on host element. If component state needs to be reflected on child elements in the surface DOM/slots, those children should themselves be custom elements with their own implementation scripts/classes handling the state reflection.
1. Children of custom elements that are reflected into the shadow DOM via slots should have all styling reverted by the outer document's stylesheet. This looks like `my-element:defined > * { all: revert }`.

## Mockups
```html
<!-- fallback experience: normal h[2-6] + p progression -->
<!-- note reflected tab state: tcds-tab[selected?] -->
<tcds-tabs headings="h2">
  <tcds-tab>
    <h2>My tab 1</h2>
    <p>My tab content 1</p>
  </tcds-tab>
  <tcds-tab selected>
    <h2>My tab 2</h2>
    <p>My tab content 2</p>
  </tcds-tab>
</tcds-tabs>

<!-- fallback experience: normal h[2-6] + p progression -->
<!-- note reflected section state: tcds-accordion-section[open?] -->
<tcds-accordion headings="h2">
  <tcds-accordion-section>
    <h2>My accordion 1</h2>
    <p>My accordion content 1</p>
  </tcds-accordion-section>
  <tcds-accordion-section open>
    <h2>My accordion 2</h2>
    <p>My accordion content 2</p>
  </tcds-accordion-section>
</tcds-accordion>

<!-- fallback experience: horizontal scroller with scroll-snapping -->
<!-- notice reflected slide state: tcds-slide[selected?] -->
<!-- controls, autoplay, aria, etc. added via shadow DOM/javascript -->
<tcds-carousel>
  <tcds-slide>Slide 1</tcds-slide>
  <tcds-slide selected>Slide 2</tcds-slide>
</tcds-carousel>
```