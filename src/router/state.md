---
description: >-
  The state handler behind a Stratox Pilot dispatcher: read the current request, dispatch the current page again
  with update(), and what is kept in the browser's history.
---

# State

Every dispatcher has a state handler: the object that holds the current request and talks to the browser's
history. `dispatcher.getStateHandler()` returns it. You rarely need it; the most common use is to dispatch the page
the user is on again, for example after its data changed.

```js
import { Router, Dispatcher } from '@stratox/pilot';

const router = new Router();
router.get('/', 'home');
router.get('/shop', 'shop');

const dispatcher = new Dispatcher();
const state = dispatcher.getStateHandler();
dispatcher.dispatcher(router, dispatcher.serverParams('fragment'), (response) => {
  console.log(response.controller, state.get('filter'));
});

dispatcher.navigateTo('#shop');
console.log(JSON.stringify(state.get()));
```

{% code title="Result" %}
```
home
shop
{"method":"GET","request":{"path":"#shop","get":{},"post":{}}}
```
{% endcode %}

`state.get()` is the current request: its method and its `path`, `get` and `post`. `state.get(key)` reads one
value, and `undefined` when it is not there.

## Dispatch the current page again

`state.update(values)` merges the values into the current state and dispatches the current request again. During
that dispatch, `state.get(key)` gives the new values:

```js
state.update({ filter: 'red' });
```

{% code title="Result" %}
```
shop red
```
{% endcode %}

`state.update()` without values only dispatches again. It adds no history entry.

The values are not stored in the browser's history. After the user goes to another page and back, the page is
dispatched with the state of its history entry, without them:

```js
dispatcher.navigateTo('#');
```

{% code title="Result after Back" %}
```
home
shop
```
{% endcode %}

To keep a value with a page, put it in the address: `navigateTo('#shop', { filter: 'red' })` gives it as
`request.get` every time the page is dispatched, also after Back.

## Methods

| Method | What it does |
| --- | --- |
| `get(key, fallback)` | The current state, or one value of it; `fallback` when it is missing. |
| `update(values)` | Merges the values into the state and dispatches the current request again. |
| `set(values)` | Merges the values into the state without dispatching. |
| `setDefault(values)` | Adds the values whose keys the state does not have yet. |
| `refresh()` | Dispatches the current request again, without changing the state. |
| `pushState(path, state)` | Adds a history entry and dispatches it; the navigation methods use this. |
| `on(event, handler)`, `off(event)`, `emit(event, data)` | The events the dispatcher listens to, such as `popstate`. |

Each dispatcher has its own state handler, so two dispatchers on one page do not share state.
