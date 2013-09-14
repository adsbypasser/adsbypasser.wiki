# `$` Module

This module provides DOM related feature, almost all NoPicAds needs is in this module.

## Table Of Contents

* [Functions](DOM-module-reference#functions)
    - [`$.register()`](DOM-module-reference#registerhandler-void)
    - [`$()`](DOM-module-reference#selector-contextdocument-element)
    - [`$.$()`](DOM-module-reference#selector-contextdocument-element-1)
    - [`$.$$()`](DOM-module-reference#selector-contextdocument-collectionproxy)
    - [`$.removeNodes()`](DOM-module-reference#removenodesselector-contextdocument-void)
    - [`$.redirect()`](DOM-module-reference#redirecturl-void)
    - [`$.replace()`](DOM-module-reference#replaceimageurl-void)
    - [`$.postAndGo()`](DOM-module-reference#postandgourl-void)
    - [`$.post()`](DOM-module-reference#posturl-data-callback-object)
    - [`$.resetCookies()`](DOM-module-reference#resetcookies-void)
    - [`$.removeAllTimer()`](DOM-module-reference#removealltimer-void)
    - [`$.enableScrolling()`](DOM-module-reference#enablescrolling-void)

## Functions

### `$.register(handler)` {void}

Register a URL handler. `handler` should has two properties:

* `rule` {Object}

    This object describes matching rules, must contains at least one of the following properties, each is a `RegExp`:

    | property | `window.location` |
    | --------:| ----------------- |
    | `scheme` | `protocol`        |
    |   `host` | `hostname`        |
    |   `port` | `port`            |
    |   `path` | `pathname`        |
    |  `query` | `search`          |
    |   `hash` | `hash`            |

* `run(parts)` {void}

    This function will run on matched page. `parts` object contains `window.location` matched result.

Example:

```javascript
$.register({
  rule: {
    host: /(example)\.com$/,
  },
  run: function (parts) {
    _.info(parts.host[1]);
    // 'example'
  },
});
```

### `$(selector, context=document)` {Element}

Although I call `$` is a module, in fact it is a function.

This function will returns the first element within the `context` (using depth-first pre-order traversal of the document's nodes) that matches the specified group of `selector` (a string containing CSS3 selectors).

If `selector` can not found in `context`, will throws `DomNotFoundError` exception.

Example:

```html
<!-- ... -->
<div id="dom-id">
  <!-- ... -->
</div>
<!-- ... -->
```

```javascript
var i = $('#dom-id');
// i is the div element
```

### `$.$(selector, context=document)` {Element}

Same as `$()`, but returns `null` instead of throw exception if not found.

Example:

```javascript
var i = $('img');
if (!i) {
  /* other action */;
}
```

### `$.$$(selector, context=document)` {CollectionProxy}

Same as `$()`, but returns all matched elements. If no element matches `selector`, an empty `CollectionProxy` returned.

Example:

```javascript
var s = $.$$('script').find(function (script) {
  return script.textContent.indexOf('redirect');
});
// s is the first matched script tag
```

### `$.removeNodes(selector, context=document)` {void}

Removes all nodes within the `context` that matches the specified group of `selector`.

Example:

```javascript
$.removeNodes('iframe');
// removes all iframe
```

### `$.redirect(url)` {void}

Redirect to `url`.

Example:

```javascript
var a = $('a');
$.redirect(a.href);
// will redirect to the link
```

### `$.replace(imageUrl)` {void}

Stays on current page, and replace page content with a image which `imageUrl` points to.

This is useful when browser can not show image directly, cause by wrong response header (e.g.: file attachment, wrong mime type ... etc.).

Example:

```javascript
var i = $('img');
$.replace(i.src);
// will remove all existing elements and insert an img element
```

### `$.postAndGo(url)` {void}

Visit `url` by `POST` method. Some special sites can not use `GET` method to get the correct content.

Example:

```javascript
var f = $('form');
$.postAndGo(f.action);
// POST to form target
```

### `$.post(url, data, callback)` {Object}

Make an AJAX request to `url` by `POST` method. `data` can be a query string or an object. `callback` will be called when the request succeed.

If `data` is an object, it will be recursively serialize to a query string.

Returns an object which has one method: `abort()`, used for canceling the request.

Example:

```javascript
$.post('/ajax', {
  args: {
    lid: 123,
    oid: 456,
  },
  opt: 'make_log',
}, function (text) {
  // parse this text
});
// POST /ajax?args%5Blid%5D=123&args%5Boid%5D=456&opt=make_log
```

### `$.resetCookies()` {void}

Removes (expires) all cookies.

### `$.removeAllTimer()` {void}

Removes all timer registered by `window.setInterval`.

### `$.enableScrolling()` {void}

Removes page's scroll lock.
