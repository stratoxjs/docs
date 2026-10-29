---
description: >-
  Reference of StratoxBuilder, the form builder that components get as context and form templates extend, and of
  StratoxTemplate, which adds the built-in field types.
---

# StratoxBuilder and StratoxTemplate

`import { StratoxBuilder, StratoxTemplate } from 'stratox'`.

* `StratoxBuilder` renders forms and components. One builder renders a whole view, one field after the other. A
  component gets it as `context`; a field method is called with it as `this`.
* `StratoxTemplate` extends it with the built-in field types. Set it, or a class that extends it, as
  `handlers.fields`; see [Custom form templates](../form-builder/custom-form-template.md).

## The field being rendered

While a field renders, these properties describe it. Read them while the method or component runs; the builder moves
on to the next field after.

| Property | What it is |
| --- | --- |
| `name` | The input's name, such as `members[0][name]`. |
| `nameJoin` | The same path with commas, `members,0,name`; written to `data-name`. |
| `nameSplit` | The parts of a group child's name, from which `name` is built. |
| `value` | The field's value, from the values object or its own `value`. |
| `label`, `description` | The field's texts, as text. |
| `attr` | The input's attributes, including `data-name`. |
| `conAttr` | The container's attributes. |
| `config` | The field's `config`. |
| `fields` | A repeater's child fields. |
| `hasFields` | Whether the field came with fields of its own. |
| `data` | The whole field definition (`FieldDefinition`), also `data.items` and `data.data`. |
| `index` | A counter of the fields rendered so far; written to `data-index` and used in ids. |

## The builder itself

| Property | What it is |
| --- | --- |
| `view` | The Stratox instance being rendered. |
| `key` | The builder's key, `'view'`; part of the field ids. |
| `json` | All views and fields of the instance, by name. |
| `values` | The values object. Set with `setValues()`. |
| `settings` | The app's settings. |
| `configList` | The `config` of every field rendered so far, merged. |
| `containerInst` | The app's service container. |
| `formMarker` | For a form without an element and with a repeater: the marker written as `data-stratox`; otherwise `null`. |

`new StratoxBuilder(json, key, settings, view, container)` makes one; Stratox does this for every render.

## Helpers for templates

| Method | What it does |
| --- | --- |
| `getAttr(defaults)` | The defaults merged with `attr`, which wins, as an escaped attribute string. |
| `getAttrStr(attributes)` | Any object as an escaped attribute string. `true` writes the bare name, `false`, `null` and `undefined` leave it out. |
| `escapeHtml(value)` | The value escaped for text or an attribute: `&`, `"`, `<`, `>`. |
| `isChecked(value)` | Whether an option is the value, or in it when the value is an array. Compared as text. |
| `getFieldID()` | The field's id, such as `wa-fi-view-3`. |
| `getClass(key)` | The class of a part of the markup, from the `classes` setting or the default. See [Styling forms](../form-builder/styling.md). |
| `classList(...classes)` | The classes joined, empty ones left out, escaped. |
| `getValidateItem(key)` | The field's `validate[key]` array, or `false`. |
| `getValidation(key, position)` | One value of `validate[key]`, or `false`. The required `*` uses `length` and `hasLength`. |
| `getValueLength(minimum)` | The number of rows in the value when it is an array, at least `minimum`. |
| `groupFactory(callback)` | Renders a repeater's rows, with their buttons when `controls` is on, and calls the callback with each row's HTML. |
| `getFields()` | All rows of the current repeater as one HTML string. |
| `hasGroupEvents()` | Whether a repeater has rendered, so the repeater buttons need their events. |
| `hasExtendedField()` | Whether the field has `fields` in its definition but did not get them through `setFields()`. |
| `isIterable(value)` | Whether the value can be looped with `for...of`. |

## Helpers for components

| Method | What it does |
| --- | --- |
| `setDefault(props)` | Adds props the component did not get. See [Components as fields](../form-builder/components-as-fields.md). |
| `bind(callback, render)` | Like `view.bind()`, for this component or field only. With a view name as `render`, for that view. |
| `addStyles(rules, key)` | Adds CSS rules, `{ selector: { property: value } }`, written once per `key` in a `<style>` block with the view. |
| `clearStyles(key)` | Removes the rules added with that key. |
| `getComponent(name)` | A registered component of the view's app, or `false`. |
| `hasComponent(name)` | Whether the name is a field method or a registered component. |
| `getField(name, type, definition)` | Like `view.getField()`. |
| `withField(name, definition)` | A new builder of the same class holding one field, to call a field method on yourself, such as `.text()`. Its container gets no field name in its id and class; prefer `getField()`. |
| `isLoading()`, `setLoading(loading)` | Read and set the field's `isLoading` flag. |
| `setValues(values)`, `get()` | Give the builder the values object, and render every field. Stratox calls these. |

A component that adds its own styles:

```js
import { Stratox } from 'stratox';

Stratox.setComponent('Badge', ({ props, context, html }) => {
  context.addStyles({ '.badge': { padding: '2px 6px', borderRadius: '4px' } }, 'badge');
  return html`<span class="badge">${props.text}</span>`;
});

const badge = new Stratox('#badge');
badge.view('Badge', { text: 'New' });
badge.execute();
```

{% code title="Result" %}
```html
<div id="badge">
  <span class="badge">New</span>
  <style type="text/css">.badge { padding: 2px 6px; border-radius: 4px; } </style>
</div>
```
{% endcode %}

## StratoxTemplate field types

Each built-in field type is a method; see [Field types](../form-builder/field-types.md) for what they render.

| Method | Field type |
| --- | --- |
| `text(helper)` | `text` |
| `password(helper)` | `password` |
| `date(helper)` | `date` |
| `datetime(helper)` | `datetime` (`datetime-local`) |
| `hidden(helper)` | `hidden` |
| `textarea(helper)` | `textarea` |
| `select(helper)` | `select` |
| `radio(helper)` | `radio` |
| `checkbox(helper)` | `checkbox` |
| `submit(helper)` | `submit` |
| `group()` | `group`, a repeater |

And the two helpers the field types are built from:

| Method | What it does |
| --- | --- |
| `container(callback)` | The field's container `<div>` with label, required `*` and description, around the callback's markup. |
| `input(helper, attributes)` | An `<input>` with the field's type, name, value, `data-index` and `attr`; `attributes` are added on top. |
