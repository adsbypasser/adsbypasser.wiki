This module provides DOM related feature, almost all AdsBypasser needs is in this module.

# Table Of Contents

* [Functions](DOM-module-reference#functions)
    + AJAX
        - [`$.get()`](DOM-module-reference#geturl-data-callback-headers-object)
        - [`$.post()`](DOM-module-reference#posturl-data-callback-headers-object)
    + Cookie
        - [`$.getCookie()`](DOM-module-reference#getcookiekey-string)
        - [`$.resetCookies()`](DOM-module-reference#resetcookies-void)
        - [`$.setCookie()`](DOM-module-reference#setcookiekey-value-string)
    + DOM
        - [`$()`](DOM-module-reference#selector-contextdocument-element)
        - [`$.$()`](DOM-module-reference#selector-contextdocument-element-1)
        - [`$.$$()`](DOM-module-reference#selector-contextdocument-collectionproxy)
        - [`$.enableScrolling()`](DOM-module-reference#enablescrolling-void)
        - [`$.removeNodes()`](DOM-module-reference#removenodesselector-contextdocument-void)
        - [`$.searchScripts()`](DOM-module-reference#searchscriptspattern-context-string)
        - [`$.toDOM()`](DOM-module-reference#todomrawhtml-xmldocument)
    + Redirecting
        - [`$.openImage()`](DOM-module-reference#openimageimgsrc-void)
        - [`$.openLink()`](DOM-module-reference#openlinkurl-void)
        - [`$.openLinkByPost()`](DOM-module-reference#openlinkbyposturl-data-void)
        - [`$.openLinkWithReferer()`](DOM-module-reference#openlinkwithrefererurl-void)
        - [`$.replace()`](DOM-module-reference#replaceimageurl-void)
    + Utility
        - [`$.captcha()`](DOM-module-reference#captchaimgsrc-cb-string)
        - [`$.inject()`](DOM-module-reference#injectunsafe-any)
        - [`$.register()`](DOM-module-reference#registerhandler-void)
        - [`$.removeAllTimer()`](DOM-module-reference#removealltimer-void)

# Functions

## `$.register(handler)` {void}

Register an URL handler. `handler` should has these properties:

* `rule` {Array|Function|Object|RegExp|String}

    This property describes URL matching rule. The matching method is depends on types.

    - Array

        Could contains serial of rules, and will stop at the first matched rule.
        Rules could be `Function`, `Object`, `RegExp`, `String`, or `Array`.

    - Function

        This variant is special.
        It will call on `DOMContentLoaded` instead of document-start.
        If you need to detect pattern by the HTML content instead of URL, please use this variant.

        This function will be called like this: `predict(url_1, url_3, url_6)`.
        `url_1` is `window.location.toString()`.
        `url_3` is an object with three properties: `scheme` (e.g.: `https`), `host` (e.g.: `example.com:8080`) and `path` (e.g.: `/dir/path.html`).
        `url_6` is an object with six properties, please see following section for detailed information.

        If the url should be accepted, please return any true value, otherwise return `null`.

        The return value will pass to handlers.

    - Object

        Must contains at least one of the following properties, each is a `RegExp` or an `Array` of `RegExp`:

        | property | `window.location` |
        | --------:| ----------------- |
        | `scheme` | `protocol`        |
        |   `host` | `hostname`        |
        |   `port` | `port`            |
        |   `path` | `pathname`        |
        |  `query` | `search`          |
        |   `hash` | `hash`            |

        The matched result will pass to handlers.

    - RegExp

        A regular expression to match whole URL.

        The matched result will pass to handlers.

    - String

        A match string described in [Match Patterns - Google Chrome][1].

        The URL will pass to handlers.

* `start(match_result)` {void}

    This function will call immediately, before DOM parsing and any external resource loading.

    The content of `match_result` is depends on `rule`.

* `ready(match_result)` {void}

    This function will call after DOM parsed.

    The content of `match_result` is depends on `rule`.

Example:

```javascript
// Object
$.register({
  rule: {
    host: /(example)\.com$/,
  },
  ready: function (parts) {
    _.info(parts.host[1]);
    // 'example'
  },
});

// String
$.register({
  rule: 'http://example.com/*',
  ready: function () {
  },
});

// Array
$.register({
  rule: [
    'http://example.com/*',
    'http://another.example.com/*',
  ],
  start: function () {
  },
});
```

## `$(selector, context=document)` {Element}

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

## `$.$(selector, context=document)` {Element}

Same as `$()`, but returns `null` instead of throw exception if not found.

Example:

```javascript
var i = $.$('img');
if (!i) {
  /* other action */;
}
```

## `$.$$(selector, context=document)` {[CollectionProxy](Core-module-reference#collectionproxy)}

Same as `$()`, but returns all matched elements. If no element matches `selector`, an empty [`CollectionProxy`](Core-module-reference#collectionproxy) returned.

Example:

```javascript
var s = $.$$('script').find(function (script) {
  return script.textContent.indexOf('redirect');
});
// s is the first matched script tag
```

## `$.removeNodes(selector, context=document)` {void}

Removes all nodes within the `context` that matches the specified group of `selector`.

Example:

```javascript
$.removeNodes('iframe');
// removes all iframe
```

## `$.toDOM(rawHTML)` {XMLDocument}

Converts the `rawHTML` text to an XMLDocument object that can be used with standards Javascript functions and AdsBypasser DOM functions as a context.

Example:

```javascript
var doc = '<html><body><a id="redirect" href="http://example.org">Redirect</a></body></html>';
// Convert our raw HTML to an XMLDocument for easier parsing
var XMLDoc = $.toDOM(doc);
var redirectURL = $('#redirect', XMLDoc);

$.openLink(redirectURL);
```

## `$.searchScripts(pattern [,context])` {String}

Finds the first script in the `context` (by default `document`) which is matched by `pattern` and return the matches.

`pattern` can be a `RegExp` or a string. If `pattern` is a `RegExp`, it will return the matched groups. If `pattern` is a string, it will return whole script content.

If `pattern` is not a `RegExp` nor a string, or given `pattern` not found, returns `null`.

Example:

```javascript
var doc = [
  '<html>',
  '<head>',
  '<script>document.location.href="http://example.org";</script>',
  '<script>var ads = "/* some complicated code */&url=example.org"</script>',
  '</head>',
  '</html>',
];
// Create a fake page for the example
var XMLDoc = $.toDOM(doc);

// Match in the scripts of the page
var matches = $.searchScripts('var ads', XMLDoc);
if (!matches.match(/url=([^&]+)/)) {
  return;
}
matches = $.searchScripts(/document\.location\.href="([^"]+)";/, XMLDoc);
var redirectURL = matches[1];

$.openLink(redirectURL);
```

## `$.openLink(url)` {void}

Redirect to `url` (HTTP referer is **not set**).

Example:

```javascript
var a = $('a');
$.openLink(a.href);
// will redirect to the link
```

## `$.openLinkWithReferer(url)` {void}

Redirect to `url` as if it was clicked by the user (HTTP referer **is set**).
Use [`$.openLink()`](DOM-module-reference#openlinkurl-void) instead unless necessary (some websites check if the referer is correctly set).

Example:

```javascript
var redirecter = $('a');
$.openLinkWithReferer(redirecter.href);
// will open a link that will redirect to the website, it checks the referer so we need to use this function
```

## `$.openLinkByPost(url[, data])` {void}

Visit `url` by `POST` method. `data` can be a query string or an object. Some special sites can not use `GET` method to get the correct content.

Example:

```javascript
var f = $('form');
$.openLinkByPost(f.action);
// POST to form target
```

## `$.openImage(imgSrc)` {void}

Redirect to the image `imgSrc`.

Example:

```javascript
var img = $('img');
$.openImage(img.src);
// will redirect to the image
```

## `$.replace(imageUrl)` {void}

Stays on current page, and replace page content with a image which `imageUrl` points to.

This is useful when browser can not show image directly, cause by wrong response header (e.g.: file attachment, wrong mime type ... etc.).

Example:

```javascript
var i = $('img');
$.replace(i.src);
// will remove all existing elements and insert an img element
```

## `$.post(url[, data[, headers]])` {Promise}

Make an AJAX request to `url` by `POST` method. `data` can be a query string or an object. `headers` is an object or an array-like object that will add and overwrite default headers.

If `data` is an object, it will be recursively serialize to a query string.

Returns a [Promise], which has an extra method: `abort()`, used for canceling the request.

Example:

```javascript
$.post('/ajax', {
  args: {
    lid: 123,
    oid: 456,
  },
  opt: 'make_log',
}).then(function (text) {
  // parse this text
});
// POST /ajax?args%5Blid%5D=123&args%5Boid%5D=456&opt=make_log
```

## `$.get(url[, data[, headers]])` {Promise}

Make an AJAX request to `url` (relative or absolute url) by `GET` method. `data` can be a query string or an object. `headers` is an object or an array-like object that will add and overwrite default headers.

If `data` is an object, it will be recursively serialize to a query string.

Returns a [Promise], which has an extra method: `abort()`, used for canceling the request.

Example:

```javascript
$.get('/frame', {
  frameinfo: {
    id: 123,
    number: 456,
  },
}).then(function (text) {
  // parse this text
});
// GET /frame?frameinfo%5Bid%5D=123&frameinfo%5Bnumber%5D=456
```

## `$.getCookie(key)` {String}

Returns the content of the cookie of the current document with name `key`.

## `$.setCookie(key, value)` {String}

Sets or replace the content of the cookie of the current document with name `key` by the value `value`.

Example:

```javascript
$.setCookie('user', 'true');
// Set the current page cookie named 'user' to the value 'true'
```

## `$.resetCookies()` {void}

Removes (expires) all cookies.


## `$.captcha(imgSrc, cb)` {String}

Perform an OCR on the image located at `imgSrc` and return the captcha string to the callback `cb`.

Example:

```javascript
var captchaSrc = $('img').src;
$.captcha(captchaSrc, 
   function(captchaString) {
      // Fill the field with the capcha string
      $('form > input#captcha').value = captchaString;
      $('form').submit();
   }
);
```

## `$.removeAllTimer()` {void}

Removes all timer registered by `window.setInterval`.

## `$.enableScrolling()` {void}

Removes page's scroll lock.

## `$.inject([unsafe])` {any}

Starting from *Firefox* 30+, the `unsafeWindow` uses new policy, see [here](https://blog.mozilla.org/addons/2014/04/10/changes-to-unsafewindow-for-the-add-on-sdk/).

In short, page-script can not normally access `Object`, `Array`, `Function` from userscript anymore. (but primitive types are okay, e.g.: `undefined`, `null`, `String`, `Number` ... etc)
Instead, you must use `$.inject` to wrap objects first.

If `unsafe` is a `Function`, returns the wrapped function. Please note you can not return function in this function.

If `unsafe` is an `Object`, returns the wrapped object. Please note the wrapped object is a **clone**, which means any changes to the wrapped object does not change the original one, and vise versa.

If `unsafe` is omitted, returns a wrapped empty object. Any changes to this object will reflect to both page-script and userscript.

Example:
```javascript
// page-script can not call wrongFunction
unsafeWindow.wrongFunction = function () {/* ... */};
// page-script can call rightFunction
unsafeWindow.rightFunction = $.inject(function () {/* ... */});

// page-script can not access property in Array or Object
unsafeWindow.aFunction([1,2,3], {a: 'b'});
// must use $.inject first
unsafeWindow.aFunction($.inject([1,2,3]), $.inject({a: 'b'}));
```


[1]: http://developer.chrome.com/extensions/match_patterns.html
[Promise]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
