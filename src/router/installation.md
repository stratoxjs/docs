---
description: >-
  Install Stratox Pilot with npm or load it from a CDN, and set up the dispatcher: caught forms and links, a root
  folder, a hash prefix and server values.
---

# Installation

## With npm

```bash
npm install @stratox/pilot
```

```js
import { Router, Dispatcher } from '@stratox/pilot';

const router = new Router();
const dispatcher = new Dispatcher();
```

Import from `@stratox/pilot` only; a path inside the package fails. It exports `Router` and `Dispatcher`, and
TypeScript types.

## From a CDN, without a build

```html
<script type="module">
  import { Router, Dispatcher } from 'https://cdn.jsdelivr.net/npm/@stratox/pilot@2/dist/index.js';

  const router = new Router();
  router.get('/', () => console.log('Pilot is running'));

  const dispatcher = new Dispatcher();
  dispatcher.dispatcher(router, dispatcher.serverParams('fragment'), (response) => response.controller());
</script>
```

{% code title="Result" %}
```
Pilot is running
```
{% endcode %}

`@stratox/pilot@2` loads the newest 2.x release; write the full version, such as `@stratox/pilot@2.0.0`, to load
the same files every time.

## Hash or path URLs

The second argument of `dispatcher.dispatcher()` says which part of the address to route:

| Server param | Routes | Use it when |
| --- | --- | --- |
| `serverParams('fragment')` | the hash: `#about` is `/about` | any host, also static ones; the server only ever sees the page |
| `serverParams('path')` | the path: `/about` | your server sends every path to the same page |
| `serverParams('auto')` | the path, or the hash when the path is `/` | pages that support both |

## Settings

Pass settings to `new Dispatcher(settings)`. All are optional:

| Setting | Default | What it does |
| --- | --- | --- |
| `catchForms` | `false` | Submitting a form on the page dispatches its method and fields instead of loading a new page. See [Form submission](form-submission.md). |
| `catchLinks` | `false` | A click on a link to the same site dispatches it with `navigateTo()` instead of loading a new page. |
| `root` | `''` | A folder the site lives in, such as `/app`. Navigating adds it to the address; routing leaves it out. |
| `fragmentPrefix` | `''` | A prefix after the `#`, such as `!` for `#!about`. |
| `server` | `{}` | Values of your own for the server params, an object or a function that returns one. |

### root

With `root: '/app'`, the route `/about` is the address `/app/about`:

```js
import { Router, Dispatcher } from '@stratox/pilot';

const app = new Router();
app.get('/about', () => console.log(`About, at ${window.location.pathname}`));

const dispatcher = new Dispatcher({ root: '/app' });
dispatcher.dispatcher(app, dispatcher.serverParams('path'), (response) => response.controller?.());
dispatcher.navigateTo('/about');
```

{% code title="Result" %}
```
About, at /app/about
```
{% endcode %}

### fragmentPrefix

With `fragmentPrefix: '!'`, hash routes are written `#!about`. `navigateTo('#about')` adds the prefix for you:

```js
import { Router, Dispatcher } from '@stratox/pilot';

const site = new Router();
site.get('/about', () => console.log(`About, at ${window.location.hash}`));

const dispatcher = new Dispatcher({ fragmentPrefix: '!' });
dispatcher.dispatcher(site, dispatcher.serverParams('fragment'), (response) => response.controller?.());
dispatcher.navigateTo('#about');
```

{% code title="Result" %}
```
About, at #!about
```
{% endcode %}

### server

`server` sets or replaces server params. Outside a browser, where there is no address, it gives the dispatcher the
path to route:

```js
import { Router, Dispatcher } from '@stratox/pilot';

const tasks = new Router();
tasks.get('/reports/{year:[0-9]+}', (params) => console.log(`Report for ${params.year}`));

const dispatcher = new Dispatcher({ server: { path: '/reports/2026' } });
dispatcher.dispatcher(tasks, dispatcher.serverParams('path'), (response) => response.controller?.(response.params));
```

{% code title="Result" %}
```
Report for 2026
```
{% endcode %}

The server params are `host` (the whole address), `hash`, `fragment`, `path`, `auto` and `query` (the query string as
an object); `dispatcher.serverParams()` without a key gives them all.
