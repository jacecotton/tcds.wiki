While the Design System does its best to be platform-agnostic, there are some constraints we observe to optimize for Drupal compatibility (and particularly Canvas).

Documented here are the sneakier gotchas we ran into and project-specific preferences, not necessarily conventions and best practices that are already well documented elsewhere.

## Naming

### Compound props
Drupal Canvas maps form widgets to known prop schemas, so it doesn't natively know how to handle arbitrary compound props (despite some examples in older Canvas/XB documentation implying otherwise):

```yml
# This doesn't work!
props:
  type: object
  properties:
    link:
      type: object
      title: Link
      properties:
        url:
          type: string
          title: Link URL
        text:
          type: string
          title: Link Text
```

Without custom shape/widget integration, a simple workaround is to use flat props:

```yml
# You have to do this instead.
props:
  type: object
  properties:
    link_url:
      type: string
      title: Link URL
    link_text:
      type: string
      title: Link Text
```

As a general rule, avoid forcing downstream developers to implement hooks for compound prop shapes. Component templates should support flat `snake_case` fallbacks to the canonical object-oriented API:

```twig
{% set link = link ?? {
  url: link_url ?? null,
  text: link_text ?? null,
} %}
```

In this example, you would still use `link.url` and `link.text` in the rest of the template and when including/embedding the template elsewhere in Twig. Note:
* Use one input form per call; when both are supplied, the compound mapping takes precedence.
* The compound props will not be validated against the component config; treat them as more "internal".

## Logic

### `null` defaults
Due to Canvas-specific constraints, to make an `enum` prop effectively default to `null` in Twig, configure it to start unset in Canvas, then normalize the missing variable in the template.

Omit `examples`, keep the prop out of `required`, and do not add `null` to `type` or `enum`. Also omit `default` so the configuration consistently documents that there is no initial selection:

```yml
props:
  type: object
  properties:
    variant:
      type: string
      title: Variant
      enum: ['secondary', 'outline']
```

This will leave the prop as `- None -` by default in Canvas, which will omit the corresponding variable entirely from the Twig context. Normalization to `null` then has to happen in Twig:

```twig
{% set variant = variant ?? null %}
```

Otherwise, `variant is not defined`, and accessing it unguarded will throw an exception (when `strict_variables: true`). And it still remains the case that other callers cannot explicitly pass anything other than one of the enumerated string values to `variant`. To set it conditionally, the object containing `variant` needs to be merged conditionally:

```twig
{{ include("tcds:button", {
  label: "My button",
}|merge(use_variant ? {
  variant: "secondary",
} : {}), with_context=false) }}
```

### Shared context
Always use explicit component inputs rather than using shared context. This prevents bugs from ambient property values, and makes debugging easier by explicitly surfacing available variables:

```twig
{{ include("tcds:button", button_props, with_context=false) }}
{% embed "tcds:button" with button_props only %}{% endembed %}
```

## Rendering
### Attributes
Always use the [`Attribute` object](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Template%21Attribute.php/class/Attribute/11.x) when working with attributes in Twig.

```twig
{% set base_class = "some-component" %}

{% do attributes.addClass(base_class) %}

<div {{ attributes }}>
  ...
</div>
```

This is probably the biggest Drupalism, however it is familiar across markup-domain Twig in other environments (see [Symfony UX Twig Component Attributes](https://symfony.com/bundles/ux-twig-component/current/index.html#attributes) from the creators of Twig, and [drupal-attribute](https://gitlab.com/nightlycommit/drupal-attribute) for JavaScript environments), so it's worth adapting for any other environment regardless.

> **Note:** Standard Drupal advice is to omit the space before `{{ attributes }}` because Drupal's `Attribute` implementation renders it already. We ignore this because, as much as possible, we do not want this component library to depend on Drupal's *particular* implementation of `Attribute`, but rather to maintain *compatibility* with it. And it is insignificant if two spaces are rendered before attributes in the rendered HTML.

Do not assume that `attributes` is provided by the caller. Normalize it with [`create_attribute`](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Template%21TwigExtension.php/function/TwigExtension%3A%3AcreateAttribute/11.x):

```twig
{% set attributes = create_attribute((attributes ?? {}) ?: {}) %}
```

This converts a mapping into an `Attribute` object, preserves an existing `Attribute` instance, or creates an empty instance when no usable value is provided.

* `attributes ?? {}` supplies an empty mapping when attributes is `undefined` or `null`.
* `?: {}` replaces any remaining falsy value with an empty mapping.

Existing `Attribute` objects, including empty ones, pass through unchanged. This preserves object identity: the caller and component share the same instance, so mutations made inside the component remain visible to the caller after rendering.

#### Serializing attribute props
For attributes that should be omitted if there is no value, use `|default(false)` with `setAttribute`:

```twig
{% do attributes.setAttribute("some-prop", some_prop|default(false)) %}
```

Even if `false` is not the "canonical" default of `some_prop`, it ensures the `some-prop` attribute does not appear if `some_prop` is `undefined` or `empty`. Importantly, this will still allow `0` or `'0'`. If the prop type is not numeric, you may need:

```twig
{% do attributes.setAttribute("some-prop", (some_prop ?? false) ?: false) %}
```

This will omit the attribute if `some_prop` is undefined, empty, or otherwise falsy (including `0` and `'0'`).

### Slots
At a minimum, you can render slots by mapping them to Twig blocks:

```twig
{% block some_slot %}{% endblock %}
```

However, we recommend supporting every slot as a simple variable as well:

```twig
{% block some_slot %}{{ some_slot ?? "" }}{% endblock %}
```

Declare `some_slot` under `slots`, not `props`.

## Syntax
### YAML
Always quote string values for `enum` values, examples, defaults, and descriptive text, as a matter of consistency with cases where there's risk of confusion or accidental type changes when using special words (i.e. `null` as `null` vs. `'null'` as `string`).

```yaml
props:
  type: object
  properties:
    variant:
      type: string
      title: Variant
      enum: ['secondary', 'outline']
```