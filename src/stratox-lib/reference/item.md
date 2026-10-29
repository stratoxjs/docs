---
description: >-
  Reference of StratoxItem, the object that view() and form() return: its properties, setters, update() and the
  static helpers.
---

# StratoxItem

`view()` and `form()` return a `StratoxItem`: the view or form field with its data. You use it to describe a form
field with setters, and to change and update a view. The class is not exported; in TypeScript, use
`import type { StratoxItem } from 'stratox'`.

## Setters

Each setter changes the item and returns it, so they chain: `form.form('size').setType('select').setLabel('Size')`.
See [Form builder](../form-builder/form-builder.md) for what each one does to a field.

| Setter | Sets |
| --- | --- |
| `setType(type)` | `type`: the field type or component. |
| `setLabel(text)` | `label`. |
| `setDescription(text)` | `description`. |
| `setName(name)` | `name`. |
| `setAttr(attributes)` | `attr`. |
| `setConfig(config)` | `config`. |
| `setFields(fields)` | `fields` of a repeater; also marks `hasFields`. A `StratoxItem` in it renders only inside the group (`inGroup`). |
| `setItems(items)` | `items` of a select, radio or checkbox. |
| `setValue(value)` | `value`. |
| `setData(data)` | `data`: a view's props, or the props of a component used as a field. Replaces the object. |
| `setLoading(loading)` | `isLoading`. |

## Change and update

| Method | What it does |
| --- | --- |
| `set(data)` | A view: merges `data` into its data. A form field: merges `data` into the item itself. With a function, calls it with the data (view) or the item (field). Returns the item. |
| `update(data)` | Merges `data` into this view's data and renders the instance. |
| `update(name, data)` | Updates another view of the same instance, like `view.update(name, data)`. |
| `merge(object)` | Merges an object into the item itself. Returns the item. |

```js
import { Stratox } from 'stratox';

Stratox.setComponent('Status', ({ props, html }) => html`<p>${props.text}</p>`);

const status = new Stratox('#status');
const item = status.view('Status', { text: 'Waiting' });
status.execute();

item.set({ text: 'Done' }).update();
console.log(item.getName(), item.getCompType(), item.data.text);
```

{% code title="Result" %}
```
Status#defualt view Done
```
{% endcode %}

## Reading

| Member | What it is |
| --- | --- |
| `getName()` | The name: a view's name with its key, such as `Status#defualt`, or a field's name. |
| `getType()` | `type`. |
| `getCompType()` | `'view'` or `'form'`. |
| `get()` | The item's settings (`getObj()`) with its `data` merged in, as one object. |
| `getObj()` | The settings as an `ItemObject`: `type`, `label`, `description`, `name`, `attr`, `config`, `fields`, `items`, `data`, `hasFields`, `value`. |
| `toString()` | The HTML of the whole instance the item belongs to, rendered again. |

A view without a key gets the key `defualt`, spelled that way in the code; `update('Status', ...)` finds it without
the key.

## Properties

`type`, `label`, `description`, `name`, `attr`, `config`, `fields`, `items`, `value` and `data` hold what the setters
set. Also:

| Property | What it is |
| --- | --- |
| `compType` | `'view'` or `'form'`, as `getCompType()` gives. |
| `hasFields` | `true` when `setFields()` gave the item fields. |
| `inGroup` | `true` for an item passed to a group's `setFields()`: it renders only inside the group. |
| `isLoading` | Set by `setLoading()`. |

## Static helpers

Stratox makes items with these; you seldom need them.

| Member | What it does |
| --- | --- |
| `StratoxItem.view(key, data)` | A view item. |
| `StratoxItem.form(name, data)` | A form field item of type `text`, with `data` merged in. |
| `StratoxItem.fromData(type, data)` | An item of a type, with `data` merged in. |
| `StratoxItem.getViewName(name)` | The view name with its key: `'Card'` gives `'Card#defualt'`. |
| `setContainer(container)` | Links the item to its instance, which `update()` and `toString()` use. `view()` and `form()` do this. |
