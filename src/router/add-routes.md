---
description: >-
  Routes in Stratox Pilot: methods, patterns with names, params, optional parts, catch-alls, settings per route, and
  the rules that decide which route answers a request.
---

# Routes

A route is a method, a pattern and a controller. When the address matches the pattern, the dispatcher gives you the
route's controller and the parts of the address you asked for.

The examples on this page share one router and a dispatcher that logs what it found. A controller can be any value;
here each one is a name:

```js
import { Router, Dispatcher } from '@stratox/pilot';

const router = new Router();
router.get('/', 'home');

const dispatcher = new Dispatcher();
dispatcher.dispatcher(router, dispatcher.serverParams('fragment'), (response, status) => {
  console.log(status, response.controller, JSON.stringify(response.params));
});
```

{% code title="Result" %}
```
200 home {}
```
{% endcode %}

## Methods

`get`, `post`, `put` and `delete` add a route for one method; `map` for one or several:

```js
router.get('/about', 'about page');
router.post('/contact', 'send message');
router.map(['PUT', 'DELETE'], '/account', 'change account');

dispatcher.navigateTo('#about');
dispatcher.postTo('#contact', { message: 'Hello' });
dispatcher.mapTo('DELETE', '#account');
```

{% code title="Result" %}
```
200 about page {"0":"about"}
200 send message {"0":"contact"}
200 change account {"0":"account"}
```
{% endcode %}

`navigateTo()` sends a GET; `postTo()`, `putTo()`, `deleteTo()` and `mapTo()` the others. Forms the dispatcher
catches send their own method; see [Form submission](form-submission.md).

## Patterns and params

Text in a pattern matches exactly. A part in curly brackets is a regular expression, and with a name before a colon,
`{name:regex}`, its value is in `params` under that name:

```js
router.get('/articles/{id:[0-9]+}/{slug:[^/]+}', 'article');

dispatcher.navigateTo('#articles/824/hello-world');
```

{% code title="Result" %}
```
200 article {"0":"articles","id":"824","slug":"hello-world"}
```
{% endcode %}

* Each value in `params` is a string, URL-decoded. Escape it when you write it into HTML (Stratox's `html` does).
* Plain segments and unnamed `{regex}` parts are in `params` by position: `params[0]` is `"articles"`.
* Keep `{` and `}` out of the regular expression: `{year:[0-9]{4}}` never matches. Write `{year:[0-9]+}` or
  `{year:[0-9][0-9][0-9][0-9]}`.
* `response.vars` is the older form of `params`, kept for existing code: each value is an array of matched segments,
  HTML-escaped. Prefer `params`.

A part can mix text and an expression, and a name can cover several segments:

```js
router.get('/posts/{id:post-[0-9]+}', 'post');
router.get('/{section:help/faq}', 'faq');

dispatcher.navigateTo('#posts/post-12');
dispatcher.navigateTo('#help/faq');
```

{% code title="Result" %}
```
200 post {"0":"posts","id":"post-12"}
200 faq {"section":"help/faq"}
```
{% endcode %}

## Optional parts

Put a part in brackets with a question mark, without its leading slash, to make it optional:

```js
router.get('/news/({year:[0-9]+})?', 'news');

dispatcher.navigateTo('#news');
dispatcher.navigateTo('#news/2026');
```

{% code title="Result" %}
```
200 news {"0":"news"}
200 news {"0":"news","year":"2026"}
```
{% endcode %}

## Catch-all

`.+` matches the rest of the address, slashes included:

```js
router.get('/shop/{category:.+}', 'shop');

dispatcher.navigateTo('#shop/furniture/sofas');
dispatcher.navigateTo('#shop');
```

{% code title="Result" %}
```
200 shop {"0":"shop","category":"furniture/sofas"}
404 null {}
```
{% endcode %}

A catch-all needs at least one segment, so `#shop` alone is a 404. Add `router.get('/shop', ...)` for it.

## How a route is chosen

1. Routes are tried in the order you add them. The **first** route whose pattern matches the **whole** path and
   that accepts the method wins: status 200.
2. If none does, but a route for another method matches the path, the status is **405**. Otherwise it is **404**.
   See [Errors](errors.md).
3. Text outside `{...}` matches exactly, after URL decoding, and case matters: `/about/` is not `/about`, and
   `/About` is not `/about`.
4. The path is split on `/` before it is decoded, so an encoded slash (`%2F`) stays inside its segment.

Add specific routes before general ones:

```js
router.get('/team', 'team page');
router.get('/{page:[a-z]+}', 'any page');

dispatcher.navigateTo('#team');
dispatcher.navigateTo('#careers');
```

{% code title="Result" %}
```
200 team page {"0":"team"}
200 any page {"page":"careers"}
```
{% endcode %}

The same pattern for the same method can never be reached a second time, so adding it again throws:

```js
try {
  router.get('/about', 'about again');
} catch (error) {
  console.log(error.message);
}
```

{% code title="Result" %}
```
Argument 2 (pattern: /about) already exists for GET.
```
{% endcode %}

## Settings per route

The last argument of a route is an object of your own, given back as `response.config`. Use it for a page title, a
layout, or whether a page needs a login:

```js
const pages = new Router();
pages.get('/admin', 'admin', { login: true, title: 'Admin' });

const admin = new Dispatcher();
admin.dispatcher(pages, admin.serverParams('fragment'), (response) => {
  if (response.config?.login) console.log(`${response.config.title} needs a login`);
});
admin.navigateTo('#admin');
```

{% code title="Result" %}
```
Admin needs a login
```
{% endcode %}

`router.getRouters()` returns every route, with its `verb`, `pattern`, `controller` and `config`.
