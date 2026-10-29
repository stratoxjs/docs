---
description: >-
  Stratox Pilot is a small JavaScript router: it maps URLs to your code and changes pages without a reload, with
  hash or path URLs, patterns with names, forms, links and the browser's back button.
---

# Introduction

**Change pages without a reload, with a router of about 4 kB.**

Stratox Pilot maps URLs to your code. Give it routes, and it tells you which one matches the address, with the parts
of the URL you asked for. It changes the address without a reload, follows the browser's back and forward buttons,
and can take over the links and forms of your page.

```bash
npm install @stratox/pilot
```

## Why Pilot

* **Small.** About 4 kB minified and gzipped. Zero dependencies.
* **Your structure.** A route's controller can be anything: a function, a component, a name. Pilot finds the route
  and gives you the result; what happens next is your code.
* **Patterns that read well.** `/articles/{id:[0-9]+}/{slug:[^/]+}` gives you `params.id` and `params.slug`. Text
  outside `{...}` matches exactly, so a route means what it says.
* **Hash or path URLs.** `#about` works on any static host; `/about` works when your server sends every path to the
  page.
* **Forms and links too.** GET, POST, PUT and DELETE routes, caught form submissions, caught links, 404 and 405.
* **Made for Stratox, works without it.** Use it with [Stratox](https://stratox.wazabii.se/stratox.js) views or any
  other code. TypeScript types included.

## A complete example

Three routes and a page for everything else. The dispatcher reads the address and calls back with the route that
matches:

```js
import { Router, Dispatcher } from '@stratox/pilot';

const router = new Router();
router.get('/', () => console.log('Start page'));
router.get('/about', () => console.log('About us'));
router.get('/articles/{id:[0-9]+}/{slug:[^/]+}', (params) => {
  console.log(`Article ${params.id}: ${params.slug}`);
});
router.notFound(() => console.log('Page not found'));

const dispatcher = new Dispatcher();
dispatcher.dispatcher(router, dispatcher.serverParams('fragment'), (response, status) => {
  response.controller(response.params, response, status);
});
```

On a page opened at `https://example.com/#articles/824/hello-world`:

{% code title="Result" %}
```
Article 824: hello-world
```
{% endcode %}

`navigateTo()` changes the address, adds a history entry and dispatches again, without a reload:

```js
dispatcher.navigateTo('#about');
dispatcher.navigateTo('#pricing');
```

{% code title="Result" %}
```
About us
Page not found
```
{% endcode %}

The browser's back button dispatches too:

{% code title="Result after Back" %}
```
About us
```
{% endcode %}

## Where to go next

* [Installation](installation.md): npm or a CDN, and the dispatcher's settings.
* [Routes](add-routes.md): patterns, names, optional parts and how a route is chosen.
* [Errors](errors.md): pages for 404 and 405.
