---
description: >-
  Reference of the Stratox class: the constructor, the static app API and every instance method, plus StratoxApp,
  StratoxObserver and the markup helpers html, raw, escape and SafeHtml.
---

# Stratox

`import { Stratox } from 'stratox'`. An instance holds the views and form fields of one element and renders them.

## Constructor

`new Stratox(element, app)`

* `element`: a CSS selector, an element, or a list of elements (`ElementList`). Leave it out to build HTML without
  writing it to the page.
* `app`: a `StratoxApp` from `Stratox.createApp()`. Leave it out for the default app.

## Static members

| Member | What it does |
| --- | --- |
| `Stratox.app` | The default app. |
| `Stratox.createApp(settings)` | Makes a `StratoxApp` with its own settings, components and services. See [Apps on one page](../apps.md). |
| `Stratox.setConfigs(settings)` | Changes settings of the default app. See [Configuration](../configuration.md). |
| `Stratox.getConfigs(key)` | A setting of the default app; all of them without `key`. |
| `Stratox.setComponent(name, component)` | Registers a component in the default app. |
| `Stratox.getFormHandler()` | The form field class of the default app: `handlers.fields`, or `StratoxBuilder`. |

## Views and fields

| Method | What it does |
| --- | --- |
| `view(component, props)` | Adds a view: a component name (`'Card'`, `'Card#key'`), a function, or `{ key: component }`. Returns its `StratoxItem`. |
| `form(name, definition)` | Adds a form field. Returns its `StratoxItem`, whose setters describe it. |
| `add(name, definition)` | Adds a form field from a plain definition, or a `StratoxItem`. Returns the instance. |
| `partial(component, props, callback)` | Renders a component inline and returns its markup. See [Partials and blocks](../partials-and-blocks.md). |
| `block(component, props, callback)` | Writes an element that the component renders into after this view. |
| `getField(name, type, definition)` | A form field rendered on its own, as a `StratoxItem`; its `toString()` is the field's HTML. Inside `html`, wrap it in `raw()`. |
| `getItem()` | The item of the last `view()` or `form()` call. |
| `withComponent(name, component)` | Registers a component in this view's app. |
| `getComponent(name)` | A registered component of this view's app, or `null`. |

## Rendering

| Method | What it does |
| --- | --- |
| `execute(callback)` | Renders every view and field into the element, and returns the HTML. The callback runs after each render. |
| `ready()` | A promise that settles when the last `execute()` has rendered, also components loaded from the `directory`. |
| `getResponse()` | The HTML of the last render. |
| `hasView()` | Whether the instance has rendered. |
| `done(callback)` | Called after every render: `'load'` the first time, `'update'` after. See [Updating views](../template-engine/updating-views.md). |
| `onload(callback)` | Called once, after the first render. |
| `eventOnload(callback, time)` | Calls the callback on a timer (`setTimeout`). |

## Updating

| Method | What it does |
| --- | --- |
| `update(name, data)` | Merges the data into the view or form field with that name, and renders. `data` can be a callback. |
| `update(callback)` | Calls the callback with each view's data and item, then renders. |
| `update()` | Renders again as it is. |
| `updateAll(callback, render)` | Like `update(callback)`; with `false` as `render` it only changes the data. |

## Events

| Method | What it does |
| --- | --- |
| `on(event, callback, render)` | An attribute for a tag that handles the event without inline JavaScript. See [Events](../events.md). |
| `bind(callback, render)` | JavaScript for an inline attribute such as `onclick`; calls `preventDefault()`. |
| `bindEvent(elements, event, selector, callback)` | Adds a listener to elements; with a selector, for the elements inside that match it. Each element gets an `off()` method. |

## Form values

| Method | What it does |
| --- | --- |
| `setValues(values)` | Gives the form its values object. See [Form builder](../form-builder/form-builder.md). |
| `getValues()` | The values object, kept up to date while the user changes the form. |

## Element, app and ids

| Method | What it does |
| --- | --- |
| `setElement(element)` | Sets the element to render into, after construction. |
| `getElement()` | The element list the instance renders into. |
| `getApp()` | The view's `StratoxApp`. |
| `getConfig(key)` | A setting of the view's app. |
| `container()` | The app's service container (`StratoxContainer`). See [Services](../advanced-features/container.md). |
| `getID(prefix)` | An id from the app's count of renders, such as `stratox-el-3`; with a prefix, `stratox-label-3`. Use it to tie a `<label for>` to its input. |

A form field outside the form builder, written into a component with `getField()`:

```js
import { Stratox, StratoxTemplate } from 'stratox';

Stratox.setConfigs({ handlers: { fields: StratoxTemplate } });

Stratox.setComponent('Newsletter', ({ view, html, raw }) => html`
  <section>
    <h2>Newsletter</h2>
    ${raw(view.getField('email', 'text', { label: 'Your email', attr: { type: 'email' } }))}
  </section>
`);

const newsletter = new Stratox('#newsletter');
newsletter.view('Newsletter');
newsletter.execute();
```

{% code title="Result" %}
```html
<div id="newsletter">
  <section>
    <h2>Newsletter</h2>
    <div id="wa-fi-view-0" data-index="0" class="mb-15 field-email w-full">
      <label>Your email<div class="message hide"></div></label>
      <input type="email" name="email" value="" data-index="0" data-name="email">
    </div>
  </section>
</div>
```
{% endcode %}

## StratoxApp

`import { StratoxApp } from 'stratox'`. Make one with `Stratox.createApp(settings)` or `new StratoxApp(settings)`.

| Method | What it does |
| --- | --- |
| `setConfigs(settings)` | Changes settings; `handlers`, `classes` and `icons` are merged one level deep. Returns the app. |
| `getConfigs(key)` | A setting; all of them without `key`. |
| `setComponent(name, component)` | Registers a component. Returns the app. |
| `getComponent(name)` | A registered component, or `null`. |
| `container()` | The app's `StratoxContainer`. |

## Markup helpers

`import { html, raw, escape, SafeHtml } from 'stratox'`; components also get `html`, `raw` and `escape` in their
object. See [Safe markup](../safe-markup.md).

| Member | What it does |
| --- | --- |
| `` html`...` `` | A tagged template: escapes every value in it, keeps `SafeHtml` values as markup, joins arrays, leaves out `null`, `undefined` and `false`, and prefixes script URLs with `unsafe:`. Returns `SafeHtml`. |
| `raw(markup)` | Marks trusted markup as `SafeHtml`. |
| `escape(value)` | The value as escaped text: `&`, `<`, `>`, `"` and `'`. |
| `SafeHtml` | The class of markup that is inserted as it is. `toString()` gives its HTML. |

## StratoxObserver

`import { StratoxObserver } from 'stratox'`. Each instance renders through an observer; you rarely need one yourself.

| Member | What it does |
| --- | --- |
| `new StratoxObserver(data)` | An observer of a data object. |
| `set(changes)` | Merges changes into the data, or calls a function with it; notifies once listening. |
| `factory(callback)` | Adds a callback that `notify()` calls with the data. |
| `listener()` | Starts listening: from now on `set()` notifies. |
| `notify()` | Calls every callback, then the global hook. |
| `stop()` | Empties the data and removes the callbacks. |
| `StratoxObserver.notified(callback)` | A global hook, called on every notify of every observer; `null` removes it. |

## StratoxContainer

`import { StratoxContainer } from 'stratox'`. The service container; its methods are on the
[Services](../advanced-features/container.md) page.
