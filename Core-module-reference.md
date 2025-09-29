This is the core module, provides some useful basic feature.

# Table Of Contents

* [Classes](Core-module-reference#classes)
    - [`_.AdsBypasserError`](Core-module-reference#_adsbypassererror)
        + [Constructors](Core-module-reference#constructors)
            * [`_.AdsBypasserError()`](Core-module-reference#_adsbypassererrormessage)
        + [Properties](Core-module-reference#properties)
            * [`name`](Core-module-reference#name-string)
            * [`message`](Core-module-reference#message-string)
* [Functions](Core-module-reference#functions)
    - [`_.partial()`](Core-module-reference#_partialcallback--function)
    - [`_.find()`](Core-module-reference#_findcollection-fn-array)
    - [`_.forEach()`](Core-module-reference#_foreachcollection-fn-void)
    - [`_.isString()`](Core-module-reference#_isstringvalue-boolean)
    - [`_.wait()`](Core-module-reference#_waitmsdelay-promise)
    - [`_.tryEvery()`](Core-module-reference#_tryeverymsdelay-fn-promise)
    - [`_.nop()`](Core-module-reference#_nop-void)
    - [`_.none`](Core-module-reference#_none-object)
    - [`_.info()`](Core-module-reference#_info-void)
    - [`_.warn()`](Core-module-reference#_warn-void)
    - [`_.register()`](Core-module-reference#_registerhandler-void)
    - [`_.evil()`](Core-module-reference#_evilscript-any)
* [Concept](Core-module-reference#concept)
    * [URL pattern](Core-module-reference#url-pattern)

# Classes

## `_.AdsBypasserError`

This is the basic exception class.

It keeps call stack information and provides convenient class inheritance method to create new exception classes.

Example:

```javascript
function Method () {
  // ...
  throw new _.AdsBypasserError('catch me if you can');
  // ...
}
```

### Constructors

#### `_.AdsBypasserError(message)`

Creates an exception class.
`message` is the error message.
Subclasses should chain this constructor.

### Properties

#### `name` {String}

The name of this exception.

#### `message` {String}

The error message.

# Functions

## `_.partial(callback, [...])` {Function}

`_.partial` returns a new function that partially applies arguments on `callback`.

Example:

```javascript
function sum3 (a, b, c) {
  return a + b + c;
}
var sum1 = _.partial(sum3, 1, 2);
sum1(3);
// same as sum3(1, 2, 3)
```

## `_.find(collection, fn)` {Array}

Finds the first matched result in the `collection` which passes the test implemented by the provided function `fn`.

`fn` accepts three arguments: `value`, `key` and `self`.
This function should return `_.none` if not matched, otherwise it could return any object.

`_.find()` will return an array which has three items:

    0. the matched element's index/key
    1. the matched element itself
    2. the object returned from `fn`

If not found, it will return `[_.none, _.none, _.none]`.

Example:

```javascript
let [index, value, rv] = _.find([1, 2, 3], (v) => {
  if (v === 2) {
    return 'matched!';
  } else {
    return _.none;
  }
});
console.info(index, value, rv);
// 1, 2, matched!
```

## `_.forEach(collection, fn)` {void}

Iterate items in `collection`. `fn` accepts three arguments: `value`, `key` and `self`.

Example:

```javascript
_.forEach({a: 1, b: 2, c: 3}, (v, k) => {
  console.info(k, v);
});
// a 1
// b 2
// c 3
```

## `_.isString(value)` {Boolean}

Determines given value is a `String`.

## `_.wait(msDelay)` {Promise}

Returns a promise that resolves after `msDelay` milliseconds.

Example:

```javascript
_.wait(500).then(function () {
    // do stage 1
    return _.get('url');
}).then(function (data) {
    // do stage 2
});
```

## `_.tryEvery(msDelay, fn)` {Promise}

Calls `fn` every `msDelay` milliseconds, until the return value of `fn` is not `_.none`, resolves with the returned value.

Example:

```javascript
_.tryEvery(500, function () {
    var link = findLink();
    if (link) {
        return link;
    } else {
        return _.none;
    }
}).then(function (link) {
    $.openLink(link);
});
```

## `_.nop([...])` {void}

`_.nop` is a function accepting any argument and doing nothing.

## `_.none` {Object}

`_.none` is a special object that indicates an invalid value.

## `_.info([...])` {void}

`_.info` is a wrapper of `console.info` and adds `'AdsBypasser: '` in front of the message.

## `_.warn([...])` {void}

`_.warn` is a wrapper of `console.warn` and adds `'AdsBypasser: '` in front of the message.

## `_.register(handler)` {void}

Register an URL handler. `handler` should has these properties:

* `rule` {Array|Function|Object|RegExp|String}

    This property describes URL matching rule. Please look [URL pattern](Core-module-reference#url-pattern) section for a detailed information.

* `start(match_result)` {void}

    This function will call immediately, before DOM parsing and any external resource loading.

    The content of `match_result` is depends on `rule`.

* `ready(match_result)` {void}

    This function will call after DOM parsed.

    The content of `match_result` is depends on `rule`.

Example:

```javascript
// Object
_.register({
  rule: {
    host: /(example)\.com$/,
  },
  async ready (parts) {
    _.info(parts.host[1]);
    // 'example'
  },
});

// String
_.register({
  rule: 'http://example.com/*',
  async ready () {
  },
});

// Array
_.register({
  rule: [
    'http://example.com/*',
    'http://another.example.com/*',
  ],
  async start () {
  },
});
```

# Concept

## URL pattern

The URL pattern used in `_.register` can be the following types.

### Array

Contains serial of rules, and will stop at the first matched rule.
Rules can be `Function`, `Object`, `RegExp`, `String`, or `Array`.

### Function

This variant is special.
It will call on `DOMContentLoaded` instead of document-start.
If you need to detect pattern by the HTML content instead of URL, please use this variant.

This function will be called like this: `predict(url_1, url_3, url_6)`.
`url_1` is `window.location.toString()`.
`url_3` is an object with three properties: `scheme` (e.g.: `https`), `host` (e.g.: `example.com:8080`) and `path` (e.g.: `/dir/path.html`).
`url_6` is an object with six properties, please see following section for detailed information.

If the url should be accepted, please return any value which can be evaluated as `true`, otherwise return `null`.

The return value will pass to the URL handler.

### Object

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

### RegExp

A regular expression to match whole URL.

The matched result will pass to handlers.

### String

A match string described in [Match Patterns - Google Chrome][1].

The URL will pass to handlers.


[1]: https://developer.chrome.com/extensions/match_patterns


## `_.evil(script)` {Any}

A semi-sandboxed `eval` function.

Example:

```javascript
// script on the page
const rawText = 'GM_getValue('...')';

// blocked by eslint
eval(rawText);

// should throw exception talking about GM_getValue is undefined
_.evil(rawText);
```
