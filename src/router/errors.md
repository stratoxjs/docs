---
description: >-
  Handle addresses that no route answers in Stratox Pilot: a 404 page with notFound(), a 405 page with error(), and
  the older [STATUS_ERROR] route.
---

# Errors

When no route answers a request, the dispatcher still calls back, with status 404 or 405:

* **404 Not Found:** no route matches the path.
* **405 Method Not Allowed:** a route matches the path, but not with this method, such as a GET to a POST-only path.

On a 404 or 405, `response.path`, `response.params` and `response.vars` are empty, and the controller is the one
you set for that status.

## notFound() and error()

```js
import { Router, Dispatcher } from '@stratox/pilot';

const router = new Router();
router.post('/contact', 'send message');
router.notFound('not found page');
router.error(405, 'wrong method page');

const dispatcher = new Dispatcher();
dispatcher.dispatcher(router, dispatcher.serverParams('fragment'), (response, status) => {
  console.log(status, response.controller);
});

dispatcher.navigateTo('#pricing');
dispatcher.navigateTo('#contact');
```

{% code title="Result" %}
```
404 not found page
404 not found page
405 wrong method page
```
{% endcode %}

The first line is the dispatch of the page's own address, `/`, which no route answers here.

* `router.notFound(controller, settings)` is `router.error(404, controller, settings)`.
* `router.error(status, controller, settings)` takes 404 or 405; any other status throws.
* They answer every method, and where you add them does not matter. Adding a status again replaces its controller.
* The settings come back as `response.config`, as for a route.

## Without a controller

Without a controller for the status, `response.controller` is `null`, and the dispatcher's callback decides:

```js
import { Router, Dispatcher } from '@stratox/pilot';

const plain = new Router();
plain.get('/', 'home');

const quiet = new Dispatcher();
quiet.dispatcher(plain, quiet.serverParams('fragment'), (response, status) => {
  if (status !== 200) {
    console.log(`Status ${status}, controller ${response.controller}`);
  }
});
quiet.navigateTo('#missing');
```

{% code title="Result" %}
```
Status 404, controller null
```
{% endcode %}

## The older [STATUS_ERROR] route

Code written for Pilot 1 used a GET route with the pattern `[STATUS_ERROR]` for every error. It still works, for
every status that has no controller of its own:

```js
import { Router, Dispatcher } from '@stratox/pilot';

const older = new Router();
older.get('/', 'home');
older.get('[STATUS_ERROR]', 'error page');
older.error(405, 'wrong method page');

const legacy = new Dispatcher();
legacy.dispatcher(older, legacy.serverParams('fragment'), (response, status) => {
  if (status !== 200) console.log(status, response.controller);
});
legacy.navigateTo('#missing');
legacy.postTo('#');
```

{% code title="Result" %}
```
404 error page
405 wrong method page
```
{% endcode %}

`notFound()` and `error()` say what they do; prefer them in new code.
