---
description: >-
  Let Stratox Pilot catch your forms with catchForms: GET forms become a query, POST and PUT forms send their fields,
  and the route gets the form element too.
---

# Form submission

With `catchForms: true`, submitting a form on your page dispatches its method and fields to your routes instead of
loading a new page. Write ordinary forms; the form's `action` is the path.

```html
<form action="#contact" method="post">
  <label>Name <input name="name" value="Ada"></label>
  <label>Email <input type="email" name="email" value="ada@example.com"></label>
  <button type="submit">Send</button>
</form>

<form action="#search" method="get">
  <input type="search" name="q" value="sofa">
  <button type="submit">Search</button>
</form>
```

```js
import { Router, Dispatcher } from '@stratox/pilot';

const router = new Router();
router.get('/', 'home');
router.post('/contact', 'send message');
router.get('/search', 'search');

const dispatcher = new Dispatcher({ catchForms: true });
dispatcher.dispatcher(router, dispatcher.serverParams('fragment'), (response) => {
  if (response.form) {
    console.log(response.verb, response.controller, JSON.stringify(response.request.post), response.request.get.toString());
  }
});
```

After both forms are submitted:

{% code title="Result after submitting" %}
```
POST send message {"name":"Ada","email":"ada@example.com"}
GET search {} q=sofa
```
{% endcode %}

* A POST form's fields come as `request.post`; a GET form's as the query, `request.get`.
* `response.form` is the form element, so you can reset it or show a message next to it. It is `null` for requests
  that did not come from a form.
* A form whose `action` points to another site is left to the browser.

## PUT and DELETE

HTML forms only know GET and POST. Give a form `data-method="put"` to send a PUT:

```html
<form action="#profile" method="post" data-method="put">
  <input name="nickname" value="ada">
  <button type="submit">Save</button>
</form>
```

{% hint style="warning" %}
`data-method="delete"` is sent as a GET for now. To delete, call `dispatcher.deleteTo(path, query)` from your own
submit or click handler.
{% endhint %}

## Fields with the same name

`request.post` and `request.get` keep one value per name, the last one. For checkboxes that share a name, or a
`select` with `multiple`, read all values from the form element:

```html
<form action="#order" method="post">
  <label><input type="checkbox" name="toppings[]" value="cheese" checked> Cheese</label>
  <label><input type="checkbox" name="toppings[]" value="olives" checked> Olives</label>
  <button type="submit">Order</button>
</form>
```

```js
import { Router, Dispatcher } from '@stratox/pilot';

const shop = new Router();
shop.get('/', 'home');
shop.post('/order', 'order');

const orders = new Dispatcher({ catchForms: true });
orders.dispatcher(shop, orders.serverParams('fragment'), (response) => {
  if (response.controller !== 'order') return;
  console.log(JSON.stringify(response.request.post), new FormData(response.form).getAll('toppings[]').join(', '));
});
```

{% code title="Result after ordering" %}
```
{"toppings[]":"olives"} cheese, olives
```
{% endcode %}

## With the Stratox form builder

A form from the [Stratox form builder](https://stratox.wazabii.se/stratox.js/form-builder/form-builder) is an
ordinary form inside your `<form>` tag, so Pilot catches it the same way. Its repeater fields have names such as
`days[0][title]`, which come as flat keys in `request.post`. For the nested data, read the Stratox form's
`getValues()` in the controller instead.
