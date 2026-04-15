While the Design System does its best to be platform-agnostic, there are some constraints we observe to optimize for Drupal compatibility (and particularly Canvas).

## Naming

### Compound props
Drupal Canvas uses shallow equality checks for prop updates (Redux in the frontend), so its form widget mapping doesn't natively cooperate with arbitrary compound props.

```yml
# This doesn't work!
props:
  type: object
  properties:
    link:
      type: object
      title: Link
      properties:
        href:
          type: string
          title: Link URL
        text:
          type: string
          title: Link Text
```

```yml
# You have to do this instead.
props:
  type: object
  properties:
    link_href:
      type: string
      title: Link URL
    link_text:
      type: string
      title: Link Text
```

To avoid forcing downstream developers to implement hooks for compound prop shapes, component templates should support flat `snake_case` fallbacks to the preferred object-oriented API:

```twig
{% set link = link|default({
  href: link_href,
  text: link_text,
}) %}

{# Still use `link.href` and `link.text` throughout the rest of the template. #}
```

### Prop vs. attribute parity
A component's API should match its corresponding markup as much as possible, as long as it is not also used for more generic purposes.

For instance, a prop for the URL of a link or image should use `href` and `src`, respectively, not `url`.

## Logic

### Default values
Put defaults in the `.component.yml` configuration, not in Twig.

```twig
{# Don't do this. #}
{% set some_prop = some_prop|default("Some value") %}
```

```yml
# Do this instead.
props:
  type: object
  properties:
    some_prop:
      type: string
      title: Some prop
      default: "Some value"
      examples: ["Some value"]
```

**Note:** There are still many valid use cases for `|default`, like if you have an internal variable that can contain/operates on a nullable prop. For example:

```twig
{# This is still okay. #}
{% set _classes = ["some-class", classes|default([])] %}
```

So don't blindly remove instances of `|default`.

### `null` defaults
In Canvas-compatible SDCs, the only way to have `null` defaults is for the prop to not be an `enum` and not be `required`.

Due to Canvas' transform chain, the way to make a nullable `enum` prop is to use the string `"none"` as the canonical equivalent to `null` and as the first item in the `examples` array. Example:

```yml
props:
  type: object
  properties:
    variant:
      type: string
      title: Variant
      enum: ["none", "secondary", "outline"]
      default: "none"
      examples: ["none"]
```

Then in Twig, you should test for definition, truthiness, *and* inequality to `"none"`:

```twig
{% if some_prop is defined and some_prop and some_prop != "none" %}
  ...
{% endif %}
```

Or, more concisely:

```twig
{% if some_prop|default("none") != "none" %}
  ...
{% endif %}
```

For consistency, avoid using other strings like `"default"`, `"auto"`, or `"null"`.

## Rendering
### Attributes
Always use the [`Attribute` object](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Template%21Attribute.php/class/Attribute/11.x) when working with attributes in Twig.

```twig
{% set classes = ["some-component"] %}

{% set attributes = attributes.addClass(classes) %}

<div {{ attributes }}>
  ...
</div>
```

This is probably the biggest Drupalism, however it has been abstracted as an industry-standard pattern in markup-domain Twig (see [Symfony UX Twig Component Attributes](https://symfony.com/bundles/ux-twig-component/current/index.html#attributes) from the creators of Twig, and [drupal-attribute](https://gitlab.com/nightlycommit/drupal-attribute) for JavaScript environments), so it's worth adapting any other environment to regardless.

Never assume the `attributes` is passed in the invoking context. Instantiate the object by using the [`create_attribute` function](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Template%21TwigExtension.php/function/TwigExtension%3A%3AcreateAttribute/11.x) (especially when dealing with child element attributes):

```twig
{% set attributes = attributes|default(create_attribute()) %}
{% set classes = ["some-component"] %}
{% set attributes = attributes.addClass(classes) %}

<div {{ attributes }}>
  {% set child_attributes = child_attributes|default(create_attribute()) %}
  {% set child_classes = ["some-child"] %}
  {% set child_attributes = child_attributes.addClass(child_classes) %}
  <div {{ child_attributes }}>...</div>
</div>
```

### Slots
At a minimum, you can render slots by mapping them to Twig blocks:

```twig
{% block some_slot %}{% endblock %}
```

However, we recommend supporting every slot as a simple prop as well:

```twig
{% block some_slot %}{{ some_slot }}{% endblock %}
```

Just don't define `some_slot` in the `props` object in the `.component.yml` file.