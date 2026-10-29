---
description: >-
  The Stratox Pilot dispatcher: when it dispatches, what its callback gets, every field of the response, and the
  server params it routes.
---

# Dispatcher

`dispatcher.dispatcher(router, serverParam, callback)` connects your routes to the address. It finds the route for
the current request and calls your callback with the result. What the callback does is up to you: render a view,
fetch data, or both.

```js
import { Router, Dispatcher } from '@stratox/pilot';

const router = new Router();
router.get('/product/{id:[0-9]+}/{slug:[^/]+}', 'product page', { title: 'Product' });

const dispatcher = new Dispatcher();
dispatcher.dispatcher(router, dispatcher.serverParams('fragment'), (response, status) => {
  console.log({
    verb: response.verb,
    status,
    controller: response.controller,
    config: response.config,
    path: response.path,
    params: response.params,
    vars: response.vars,
    query: response.request.get.toString(),
    post: response.request.post,
    form: response.form,
    fromHistory: response.fromHistory,
  });
});
```

On a page opened at `https://example.com/?color=red#product/72/chesterfield`:

{% code title="Result" %}
```json
{
  "verb": "GET",
  "status": 200,
  "controller": "product page",
  "config": { "title": "Product" },
  "path": ["product", "72", "chesterfield"],
  "params": { "0": "product", "id": "72", "slug": "chesterfield" },
  "vars": { "0": ["product"], "id": ["72"], "slug": ["chesterfield"] },
  "query": "color=red",
  "post": {},
  "form": null,
  "fromHistory": false
}
```
{% endcode %}

## When it dispatches

* At once, when you call `dispatcher.dispatcher()`, for the address the page was opened at.
* After `navigateTo()`, `postTo()` and the other navigation methods. See [Navigation](navigation.md).
* When the user goes back or forward in the browser's history, or changes only the hash.
* When the dispatcher catches a link or a form, with `catchLinks` or `catchForms`.

## The response

| Field | What it is |
| --- | --- |
| `verb` | The method: `GET`, `POST`, `PUT` or `DELETE`. |
| `status` | `200`, `404` or `405`, also given as the callback's second argument. See [Errors](errors.md). |
| `controller` | The matched route's controller; on 404 and 405 the error controller, or `null`. |
| `config` | The route's settings, the last argument of the route; `null` when nothing matched. |
| `path` | The path as an array of segments; empty on 404 and 405. |
| `params` | The matched parts: by name, and by position for plain segments and unnamed parts. Plain strings. |
| `vars` | The older form of `params`: arrays of segments, HTML-escaped, for code written for Pilot 1. |
| `request.get` | The query as `URLSearchParams`: `response.request.get.get('color')`. |
| `request.post` | The fields of a POST or PUT, as an object; `{}` for other methods. |
| `form` | The form element of a caught form submission, else `null`. |
| `fromHistory` | `true` when the browser's back or forward button, or a hash change, caused the dispatch. |

`this` in the callback is the dispatcher.

## Server params

The second argument says which part of the address to route. `dispatcher.serverParams(key)` returns a function that
reads that part each time the dispatcher needs it:

| Key | What it reads |
| --- | --- |
| `fragment` | The hash without `#` (and without the `fragmentPrefix`), as a path: `#about` is `/about`. |
| `path` | The path of the address, without the `root` setting. |
| `auto` | The path, or the hash when the path is `/`. |
| `hash` | The hash with `#`. |
| `host` | The whole address. |
| `query` | The query string as an object. |

`dispatcher.serverParams()` without a key returns them all, and `dispatcher.request(key)` reads the current request
the same way: `dispatcher.request('path')` is the path the dispatcher routes now.

## Loading data for a route

The dispatcher only finds the route; loading data is yours. A controller can say where its data is:

```js
const pages = new Router();
pages.get('/team/{id:[0-9]+}', '/api/team');

const people = new Dispatcher();
people.dispatcher(pages, people.serverParams('fragment'), async (response, status) => {
  if (status !== 200) return;
  const data = await fetch(`${response.controller}/${response.params.id}.json`).then((reply) => reply.json());
  console.log(`${data.name}, ${data.role}`);
});
people.navigateTo('#team/7');
```

{% code title="/api/team/7.json" %}
```json
{ "name": "Ada Lovelace", "role": "Engineer" }
```
{% endcode %}

{% code title="Result" %}
```
Ada Lovelace, Engineer
```
{% endcode %}

To render a [Stratox](https://stratox.wazabii.se/stratox.js) view per route, see With Stratox.
