---
description: >-
  Stratox ships its TypeScript types: typed components and props, settings, form field definitions, callbacks and
  results. Every exported type, and how to use it.
---

# TypeScript

Stratox is written in TypeScript and its package includes the types, so there is nothing more to install. Import
types with `import type`; they add nothing to your JavaScript. The types work with the `moduleResolution` settings
`bundler` and `nodenext`.

## Components

`Component<Props>` types a component by its props. The argument object is `ComponentArgs<Props>`, so `props` has your
type and every other key is typed too:

```ts
import { Stratox } from 'stratox';
import type { Component } from 'stratox';

interface ProductProps {
  title: string;
  price: number;
  tags?: string[];
}

const Product: Component<ProductProps> = ({ props, html }) => html`
  <article>
    <h2>${props.title}</h2>
    <p>${props.price.toFixed(2)} kr</p>
    ${props.tags?.map((tag) => html`<span>${tag}</span>`)}
  </article>
`;

Stratox.setComponent('Product', Product);

const product = new Stratox('#product');
product.view('Product', { title: 'Desk lamp', price: 349, tags: ['new'] });
product.execute();
```

{% code title="Result" %}
```html
<div id="product">
  <article>
    <h2>Desk lamp</h2>
    <p>349.00 kr</p>
    <span>new</span>
  </article>
</div>
```
{% endcode %}

| Type | What it is |
| --- | --- |
| `Component<Props>` | A component: `(this: Stratox, args: ComponentArgs<Props>) => ComponentOutput`. |
| `ComponentArgs<Props>` | The argument object: `props`, `view`, `update`, `html`, `raw`, `escape`, `services`, `helper`, `context`, and each service by its name (typed `unknown`). |
| `ComponentOutput` | What a component may return: `SafeHtml`, a string or number (shown as text), or nothing. |
| `AnyComponent` | Any component, whatever its props; for lists of components with different props. |

A component typed for its own props does not fit where `Component` with the default props is expected; use
`AnyComponent` for such a list:

```ts
import type { AnyComponent, Component } from 'stratox';

const Title: Component<{ text: string }> = ({ props, html }) => html`<h1>${props.text}</h1>`;
const Count: Component<{ count: number }> = ({ props, html }) => html`<p>${props.count}</p>`;

const components: Record<string, AnyComponent> = { Title, Count };
Object.entries(components).forEach(([name, component]) => Stratox.setComponent(name, component));
```

## Settings

`AppConfigs` types the settings that `setConfigs()`, `createApp()` and `getConfigs()` use: `directory`, `handlers`
(`fields`, `helper`), `cache`, `propagation` (and `popegation`, its older spelling), `morph`, `classes` and `icons`.
Keys of your own are allowed and typed `unknown`.

```ts
import type { AppConfigs } from 'stratox';

const settings: Partial<AppConfigs> = { directory: '/components/', cache: true, currency: 'SEK' };
Stratox.setConfigs(settings);
```

## Form fields

`FieldDefinition` types one field as plain data, for `form(name, definition)`, `add()` and repeaters' `fields`:
`type`, `name`, `label`, `description`, `value`, `attr`, `conAttr`, `items`, `fields`, `config`, `data`, `validate`,
`hasFields` and `isLoading`. A form that comes as JSON can be typed with it:

```ts
import { StratoxTemplate } from 'stratox';
import type { FieldDefinition } from 'stratox';

Stratox.setConfigs({ handlers: { fields: StratoxTemplate } });

const fields: FieldDefinition[] = [
  { name: 'email', type: 'text', label: 'Email', attr: { type: 'email' } },
  { name: 'topic', type: 'select', label: 'Topic', items: { sales: 'Sales', support: 'Support' } },
];

const contact = new Stratox('#contact');
fields.forEach((field) => contact.form(field.name ?? '', field));
contact.execute();
console.log(Object.keys(contact.getValues()).length, document.querySelectorAll('#contact [name]').length);
```

{% code title="Result" %}
```
0 2
```
{% endcode %}

`view()` and `form()` return a `StratoxItem` (a type only; the class is not exported). `ItemObject` is what its
`getObj()` returns.

## Callbacks and results

| Type | Used by |
| --- | --- |
| `ExecuteCallback` | `execute(callback)`; `this` is the view, the argument the observer. |
| `DoneCallback` | `done(callback)`: `(context, observer, reason)` with `reason` `'load'` or `'update'`. |
| `OnloadCallback` | `onload(callback)`: `(context, observer)`. |
| `UpdateCallback` | `update(name, callback)`, `update(callback)`, `updateAll()`: `(data, item)`. |
| `EventCallback` | `on()` and `bind()`: `(props, view, item, event)`, `this` the view. |
| `BoundEventCallback` | `bindEvent()`: `(event, target)`, `this` the element. |
| `PartialOptions` | The third argument of `partial()`: `modify` and `response`. |
| `PartialResult` | What `partial()` returns: `SafeHtml` with `output`, `view` and `item`. |
| `BlockCallback` | The callback of `block()`: `(data, view, item, element)`. |
| `BlockOptions` | The third argument of `block()` as an object: `modify` and `response`. |
| `BlockResult` | What `block()` returns: `SafeHtml` with `output` and `view`. |

```ts
import type { EventCallback } from 'stratox';

const addOne: EventCallback = (props) => {
  props.count = Number(props.count) + 1;
};

Stratox.setComponent('Clicker', ({ props, view, html }) => html`
  <button type="button" ${view.on('click', addOne)}>${props.count}</button>
`);
```

## Elements, keys, services and the observer

| Type | What it is |
| --- | --- |
| `ViewElement` | What `new Stratox()` and `setElement()` take: a selector, an element or an `ElementList`. |
| `ElementList` | A list of elements with `forEach`, such as a `NodeList`. |
| `ViewKey` | What `view()`, `partial()` and `block()` take: a name, a component, or `{ key: component }`. |
| `Factory` | A function set with `setFactory()`; `this` is the container. |
| `ObserverData` | The data an observer holds. |
| `ObserverCallback` | A callback of `factory()` and `StratoxObserver.notified()`. |
