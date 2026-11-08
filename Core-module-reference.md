The `_` namespace holds the parts that don't touch the DOM: registering handlers, async helpers, collection helpers, logging, and errors. It is available as a global inside every site script under `src/sites/`.

Signatures below use TypeScript-style notation for readability. Site scripts are plain JavaScript; `?` marks an optional parameter.

# Quick reference

```ts
// Handler registration
_.register(handler: {
  rule: Rule,
  start?: (match: any) => void | Promise<void>,
  ready?: (match: any) => void | Promise<void>,
}): void

// Async
_.wait(msDelay: number): Promise<void>
_.tryEvery<T>(msInterval: number, fn: () => T | typeof _.none, maxAttempts?: number): Promise<T>

// Collections (arrays, NodeLists, plain objects)
_.find<T, R>(collection, fn: (value: T, key, collection) => R | typeof _.none): [key, T, R] | [_.none, _.none, _.none]
_.forEach<T>(collection, fn: (value: T, key, collection) => void): void

// Functions
_.partial(fn: Function, ...args: any[]): Function
_.none: unique sentinel                                 // "no value"; compare with ===

// Logging
_.info(...args: any[]): void
_.warn(...args: any[]): void

// Misc
_.evil(script: string): any
_.generateRandomIP(): string

// Errors
class _.AdsBypasserError extends Error
```

# Table of contents

* [`_.register(handler)`](#_registerhandler)
    * [URL rules](#url-rules)
    * [Handler lifecycle](#handler-lifecycle)
* Async
    * [`_.wait(msDelay)`](#_waitmsdelay)
    * [`_.tryEvery(msInterval, fn, maxAttempts?)`](#_tryeverymsinterval-fn-maxattempts)
* Collections
    * [`_.find(collection, fn)`](#_findcollection-fn)
    * [`_.forEach(collection, fn)`](#_foreachcollection-fn)
* Functions
    * [`_.partial(fn, ...args)`](#_partialfn-args)
    * [`_.none`](#_none)
* Logging
    * [`_.info(...args)` / `_.warn(...args)`](#_infoargs--_warnargs)
* Misc
    * [`_.evil(script)`](#_evilscript)
    * [`_.generateRandomIP()`](#_generaterandomip)
* Errors
    * [`_.AdsBypasserError`](#_adsbypassererror)

---

# `_.register(handler)`

```ts
_.register(handler: {
  rule: Rule,
  start?: (match: any) => void | Promise<void>,
  ready?: (match: any) => void | Promise<void>,
}): void
```

Registers a handler for the pages that match `rule`. Every site script calls this at least once.

| Property | Type                      | Description |
| -------- | ------------------------- | ----------- |
| `rule`   | `Rule`                    | Which URLs this handler applies to. See [URL rules](#url-rules). |
| `start`  | `(match) => void \| Promise` | Optional. Runs right away, **before** the DOM is parsed. Use it for `$.block()`, `$.window` patches, or anything that must happen early. |
| `ready`  | `(match) => void \| Promise` | Optional. Runs after `DOMContentLoaded`. Most handlers only need this one. |

Both callbacks get the rule's match result as their only argument. Its shape depends on the rule type, as shown in [URL rules](#url-rules).

```js
_.register({
  rule: {
    host: /^(www\.)?example\.(com|net)$/,
    path: /^\/go\/(\w+)$/,
  },
  async ready(m) {
    // m.host[2] === 'com' | 'net'
    // m.path[1] === the id
    const html = await $.get(`/api/${m.path[1]}`);
    await $.openLink(JSON.parse(html).url);
  },
});
```

## URL rules

A `Rule` is one of the following:

```ts
type Rule = string | RegExp | RuleObject | Rule[];
```

### `string`: match pattern

A [Chrome match pattern][match-patterns] such as `'*://*.example.com/out/*'`. The scheme may be `*`, `http`, `https`, or `file`, and `*` as the scheme means `http` or `https`. The path is matched against `pathname + search + hash`.

**Match result:**

```ts
{ scheme: string, host: string, path: string }
// e.g. { scheme: 'https', host: 'www.example.com', path: '/out/abc?x=1' }
```

### `RegExp`

Matched against the whole URL (`location.href`).

**Match result:** the `RegExpMatchArray` from `location.href.match(rule)`.

```js
_.register({
  rule: /^https?:\/\/example\.com\/s\/(\w+)/,
  async ready(m) {
    _.info(m[1]); // the id
  },
});
```

### `RuleObject`

An object with one or more of the keys below. Each value is a `RegExp`, or an array of `RegExp` where the first one that matches is used. **All** keys given must match.

| Key      | Tested against      | Example value        |
| -------- | ------------------- | -------------------- |
| `scheme` | `location.protocol` | `'https:'` (keeps the `:`) |
| `host`   | `location.hostname` | `'www.example.com'`  |
| `port`   | `location.port`     | `'8080'` or `''`     |
| `path`   | `location.pathname` | `'/go/abc'`          |
| `query`  | `location.search`   | `'?id=1'` (keeps the `?`) |
| `hash`   | `location.hash`     | `'#top'` (keeps the `#`) |

**Match result:** an object with the same keys, each set to that key's `RegExpMatchArray`.

```js
_.register({
  rule: {
    host: [/^a\.example\.com$/, /^b\.example\.org$/],
    query: /[?&]id=(\d+)/,
  },
  async ready(m) {
    _.info(m.host[0], m.query[1]);
  },
});
```

> To read query parameters, it is usually easier to match only `host` and `path`, then use [`$.url.searchParams`](DOM-module-reference#url) in the handler.

### `Rule[]`

Tries each rule in order and uses the first one that matches. Items may be any `Rule`, including nested arrays. The match result is that rule's result.

```js
_.register({
  rule: [
    'http://example.com/*',
    { host: /^another\.example\.com$/ },
  ],
  async ready() {},
});
```

## Handler lifecycle

1. The userscript runs in the top-level frame only. It skips iframes.
2. Handlers are tried in registration order, and **only the first** whose `rule` matches runs.
3. `start(match)` is awaited.
4. The script waits for `DOMContentLoaded`.
5. `ready(match)` is awaited.

An exception or rejected promise in `start` or `ready` is logged with `_.warn` and stops that handler.

---

# Async

## `_.wait(msDelay)`

```ts
_.wait(msDelay: number): Promise<void>
```

Resolves after `msDelay` milliseconds. This is a promise version of `setTimeout`.

```js
async ready() {
  await _.wait(1000); // the site checks how long you stayed
  await $.openLink($('#continue').href);
}
```

## `_.tryEvery(msInterval, fn, maxAttempts?)`

```ts
_.tryEvery<T>(
  msInterval: number,
  fn: () => T | typeof _.none,
  maxAttempts?: number,
): Promise<T>
```

Calls `fn` every `msInterval` milliseconds until it returns something other than [`_.none`](#_none), then resolves with that value. The first call happens after `msInterval`, not right away. Use it to poll for an element or variable the page creates later.

| Parameter     | Type       | Description |
| ------------- | ---------- | ----------- |
| `msInterval`  | `number`   | Milliseconds between calls. |
| `fn`          | `() => T`  | A **synchronous** function. Return `_.none` to keep waiting. Returning `undefined`, `null`, or `false` counts as a result and resolves the promise. |
| `maxAttempts` | `number`   | Optional positive integer. If omitted, it retries forever. |

**Rejects** with whatever `fn` throws, or with `AdsBypasserError('maximum attempts reached')` once it has made `maxAttempts` calls.

**Throws** `AdsBypasserError` right away if `maxAttempts` is given and is not a positive integer.

```js
const a = await _.tryEvery(500, () => $.$('a.ready') ?? _.none, 20);
await $.openLink(a.href);
```

---

# Collections

These helpers accept arrays, `NodeList`s (for example from `$.$$()`), and plain objects. For arrays and NodeLists, `key` is the numeric index; for objects, it is the property name.

## `_.find(collection, fn)`

```ts
_.find<T, R>(
  collection: T[] | NodeList | Record<string, T>,
  fn: (value: T, key: number | string, collection) => R | typeof _.none,
): [key, T, R] | [_.none, _.none, _.none]
```

Calls `fn` on each item in order and stops at the first call that does **not** return `_.none`. Returns a 3-tuple:

| Index | Content |
| ----- | ------- |
| `0`   | the key or index of the matching item |
| `1`   | the item itself |
| `2`   | what `fn` returned |

If nothing matches, it returns `[_.none, _.none, _.none]`.

> ⚠️ This differs from `Array.prototype.find`: to skip an item, `fn` must return `_.none`, not `false`. A `false`, `undefined`, or `null` return counts as a match.

```js
const [index, value, result] = _.find([1, 2, 3], (v) => (v === 2 ? 'matched!' : _.none));
// index === 1, value === 2, result === 'matched!'
```

```js
// Use the result slot to return extracted data
const [, , token] = _.find($.$$('script'), (s) => {
  const m = s.textContent.match(/token\s*=\s*'(\w+)'/);
  return m ? m[1] : _.none;
});
if (token === _.none) {
  return;
}
```

## `_.forEach(collection, fn)`

```ts
_.forEach<T>(
  collection: T[] | NodeList | Record<string, T>,
  fn: (value: T, key: number | string, collection) => void,
): void
```

Calls `fn` on each item. Like `Array.prototype.forEach`, it cannot stop early. Use [`_.find()`](#_findcollection-fn) or `for...of` if you need to.

```js
_.forEach({ a: 1, b: 2 }, (v, k) => _.info(k, v));
// AdsBypasser: a 1
// AdsBypasser: b 2
```

---

# Functions

## `_.partial(fn, ...args)`

```ts
_.partial(fn: Function, ...args: any[]): Function
```

Returns a new function that calls `fn` with `args` placed before any arguments it receives. It works like `fn.bind(null, ...args)`, except that `this` is not bound.

**Throws** `AdsBypasserError` if `fn` is not a function.

```js
const sum3 = (a, b, c) => a + b + c;
const add3 = _.partial(sum3, 1, 2);
add3(3); // 6
```

## `_.none`

```ts
_.none: unique sentinel
```

A unique value that means "no result". [`_.find()`](#_findcollection-fn) and [`_.tryEvery()`](#_tryeverymsinterval-fn-maxattempts) use it because `undefined`, `null`, and `false` can be real results. [`$.get()` / `$.post()`](DOM-module-reference#request-data-and-headers) also accept it as a header value, meaning "omit this header".

Always compare it with `===`. Don't rely on its type: it happens to be a no-op function.

```js
if (result === _.none) { /* not found */ }
```

---

# Logging

## `_.info(...args)` / `_.warn(...args)`

```ts
_.info(...args: any[]): void
_.warn(...args: any[]): void
```

Wrappers around `console.info` and `console.warn` that add the prefix `AdsBypasser: `. They take the same arguments, including `%s` / `%o` format strings.

```js
_.info('token is %s', token);
// AdsBypasser: token is abc123
```

---

# Misc

## `_.evil(script)`

```ts
_.evil(script: string): any
```

`eval`s `script` and returns the result, with the userscript-only globals hidden. Use it to evaluate a snippet taken from the page (for example, an obfuscated expression) without giving it the userscript's privileges.

Inside `script`, these names are `undefined`: `GM`, `GM_deleteValue`, `GM_getValue`, `GM_openInTab`, `GM_registerMenuCommand`, `GM_setValue`, `GM_xmlhttpRequest`, `unsafeWindow`, `window`.

> This is a best-effort guard, **not** a security sandbox. Code can still reach other globals (`document`, `globalThis`, and so on).

```js
const code = $.searchFromScripts(/var url = (.+?);\n/)[1];
const url = _.evil(code);
```

## `_.generateRandomIP()`

```ts
_.generateRandomIP(): string
```

Returns a random IPv4 address such as `'203.0.113.42'`. Each octet is in the range 0–255, and reserved ranges are not excluded. Use it with headers like `X-Forwarded-For` for sites that limit requests per IP.

```js
const text = await $.post('/api/go', { id }, {
  'X-Forwarded-For': _.generateRandomIP(),
});
```

---

# Errors

## `_.AdsBypasserError`

```ts
class AdsBypasserError extends Error {
  constructor(message: string);
  readonly name: string;   // 'AdsBypasserError'
  message: string;
}
```

The base error class for AdsBypasser. The library throws it (or a subclass such as `DomNotFoundError` or [`AjaxError`](DOM-module-reference#ajaxerror)) when something goes wrong. Throwing it from a handler stops the handler, and the error is logged.

To create your own error type, subclass it and override the `name` getter:

```js
class TokenError extends _.AdsBypasserError {
  get name() {
    return 'TokenError';
  }
}

throw new TokenError('token not found');
```

[match-patterns]: https://developer.chrome.com/docs/extensions/develop/concepts/match-patterns
