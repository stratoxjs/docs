---
description: >-
  Navigate with Stratox Pilot: navigateTo() for pages and queries, postTo(), putTo() and deleteTo() for other
  methods, and what happens on the browser's back and forward buttons.
---

# Navigation

Each navigation method changes the address, adds an entry to the browser's history and dispatches, without a page
load. The examples on this page use this router and a dispatcher that logs each request:

```js
import { Router, Dispatcher } from '@stratox/pilot';

const router = new Router();
router.get('/', 'home');
router.get('/search', 'search');
router.post('/contact', 'send message');
router.put('/profile', 'save profile');
router.delete('/profile', 'delete profile');

const dispatcher = new Dispatcher();
dispatcher.dispatcher(router, dispatcher.serverParams('fragment'), (response) => {
  const query = response.request.get.toString();
  console.log(response.verb, response.controller, query, JSON.stringify(response.request.post), response.fromHistory);
});
```

{% code title="Result" %}
```
GET home  {} false
```
{% endcode %}

## navigateTo()

`navigateTo(path, query)` sends a GET. The path is a hash (`#search`) or a path (`/search`), as your dispatcher
routes it. Put the query in the second argument, not in the path: Pilot adds it to the address and gives it to the
route as `request.get`:

```js
dispatcher.navigateTo('#search', { q: 'sofa', page: 2 });
console.log(window.location.href);
```

{% code title="Result" %}
```
GET search q=sofa&page=2 {} false
http://localhost/?q=sofa&page=2#search
```
{% endcode %}

`pushToState()` is an older name of `navigateTo()` and does the same.

## postTo(), putTo() and deleteTo()

`postTo(path, fields)` and `putTo(path, fields)` send their fields as `request.post`. `deleteTo(path, query)`
sends a DELETE with a query. `mapTo(method, path, query, fields)` sends any of them:

```js
dispatcher.postTo('#contact', { email: 'ada@example.com' });
dispatcher.putTo('#profile', { name: 'Ada' });
dispatcher.deleteTo('#profile', { confirm: 'yes' });
```

{% code title="Result" %}
```
POST send message q=sofa&page=2 {"email":"ada@example.com"} false
PUT save profile q=sofa&page=2 {"name":"Ada"} false
DELETE delete profile confirm=yes {} false
```
{% endcode %}

`postTo()` and `putTo()` change only the path and keep the query of the current address, here the search from
before, as a link to another hash does. `navigateTo()` and `deleteTo()` set the query you give them. Fields can also
be a `FormData` object, as from a form.

## Back and forward

The browser's back and forward buttons dispatch the request of that history entry again, with `fromHistory` set
to `true`. After the three requests above, Back goes to the PUT:

{% code title="Result after Back" %}
```
PUT save profile q=sofa&page=2 {"name":"Ada"} true
```
{% endcode %}

A history entry keeps its method and fields, so Back to a page that a POST or PUT reached sends it again. Check
`fromHistory` before doing something that should happen once, such as sending a message:

```js
import { Router, Dispatcher } from '@stratox/pilot';

const once = new Router();
once.post('/contact', 'send message');

const mail = new Dispatcher();
mail.dispatcher(once, mail.serverParams('fragment'), (response) => {
  if (response.verb !== 'POST') return;
  console.log(response.fromHistory ? 'Already sent, show the receipt' : 'Sending the message');
});
mail.postTo('#contact', { message: 'Hello' });
mail.navigateTo('#');
```

{% code title="Result after Back" %}
```
Sending the message
Already sent, show the receipt
```
{% endcode %}

A change of only the hash, such as a click on `<a href="#search">`, also counts as `fromHistory`.
