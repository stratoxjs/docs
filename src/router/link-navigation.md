---
description: >-
  Let Stratox Pilot take over the links of your page with catchLinks: ordinary links change pages without a reload,
  and links that should stay with the browser do.
---

# Link navigation

With `catchLinks: true`, a click on a link to your own site goes through the dispatcher instead of loading a new
page. You write ordinary links; there is no click handler to add.

```html
<nav>
  <a href="/about">About</a>
  <a href="/search?q=sofa">Search</a>
  <a href="/report.pdf" download>Report</a>
  <a href="/legacy" data-pilot-ignore>Old page</a>
  <a href="/docs" target="_blank">Docs</a>
  <a href="https://example.org/">Elsewhere</a>
</nav>
```

```js
import { Router, Dispatcher } from '@stratox/pilot';

const router = new Router();
router.get('/', 'home');
router.get('/about', 'about page');
router.get('/search', 'search page');

const dispatcher = new Dispatcher({ catchLinks: true });
dispatcher.dispatcher(router, dispatcher.serverParams('path'), (response) => {
  console.log(response.controller, response.request.get.toString());
});
```

After clicks on About and Search:

{% code title="Result after two clicks" %}
```
home
about page
search page q=sofa
```
{% endcode %}

The query of a link comes as `request.get`, as with `navigateTo()`.

## Links left to the browser

Pilot takes a click only when it is an ordinary click on a link to the same site. These go on to the browser as
usual:

* a link with `download`, or with a `target` other than `_self`;
* a link with the attribute `data-pilot-ignore`;
* a link to another site;
* a link to an anchor on the same page, such as `#reviews`, when only the hash differs;
* a click with Ctrl, Cmd, Shift or Alt held, or with a button other than the main one;
* a click that another handler has already prevented.

For the links above:

{% code title="Result: which links Pilot takes" %}
```
/about: Pilot
/search?q=sofa: Pilot
/report.pdf: browser
/legacy: browser
/docs: browser
https://example.org/: browser
```
{% endcode %}

## Hash links

With hash routing (`serverParams('fragment')`), a link such as `<a href="#about">` changes only the hash. The
browser does that itself, and the dispatcher follows the hash change, with `fromHistory: true`. You do not need
`catchLinks` for hash links.
