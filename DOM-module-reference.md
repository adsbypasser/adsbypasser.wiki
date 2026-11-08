The `$` namespace holds everything that touches the page: querying and removing elements, reading the current URL, AJAX, cookies, and navigation. It is available as a global inside every site script under `src/sites/`.

`$` is itself a function (see [`$()`](#selector-context)), with the other helpers attached as properties.

Signatures below use TypeScript-style notation for readability. Site scripts are plain JavaScript; `?` marks an optional parameter.

# Quick reference

```ts
// Query
$(selector: string, context?: ParentNode): Element                 // throws if not found
$.$(selector: string, context?: ParentNode): Element | null
$.$$(selector: string, context?: ParentNode): NodeList
$.searchFromScripts(pattern: RegExp, context?: ParentNode): RegExpMatchArray | null
$.searchFromScripts(pattern: string, context?: ParentNode): string | null
$.toDOM(rawHTML: string): Document

// Manipulate
$.remove(selector: string, context?: ParentNode): void
$.block(selector: string | ((node: Node) => boolean), context?: Node): void
$.removeAllTimer(): void

// Location
$.url: URL                                                          // read-only, fresh copy on each access

// Navigate
$.openLink(url: string, options?: { referer?: boolean, post?: Record<string, string> }): Promise<void>
$.openImage(url: string, options?: { replace?: boolean, referer?: boolean }): Promise<void>

// AJAX
$.get(url: string, data?: string | object, headers?: object): Promise<string>
$.post(url: string, data?: string | object, headers?: object): Promise<string>

// Cookie
$.getCookie(key: string): string | null
$.setCookie(key: string, value: string): void
$.resetCookies(): void

// Page context
$.window: Window                                                    // the page's window (unsafeWindow)
```

# Table of contents

* Query
    * [`$(selector, context?)`](#selector-context)
    * [`$.$(selector, context?)`](#selector-context-1)
    * [`$.$$(selector, context?)`](#selector-context-2)
    * [`$.searchFromScripts(pattern, context?)`](#searchfromscriptspattern-context)
    * [`$.toDOM(rawHTML)`](#todomrawhtml)
* Manipulate
    * [`$.remove(selector, context?)`](#removeselector-context)
    * [`$.block(selector, context?)`](#blockselector-context)
    * [`$.removeAllTimer()`](#removealltimer)
* Location
    * [`$.url`](#url)
* Navigate
    * [`$.openLink(url, options?)`](#openlinkurl-options)
    * [`$.openImage(url, options?)`](#openimageurl-options)
* AJAX
    * [`$.get(url, data?, headers?)`](#geturl-data-headers)
    * [`$.post(url, data?, headers?)`](#posturl-data-headers)
    * [Request data and headers](#request-data-and-headers)
    * [`AjaxError`](#ajaxerror)
* Cookie
    * [`$.getCookie(key)`](#getcookiekey)
    * [`$.setCookie(key, value)`](#setcookiekey-value)
    * [`$.resetCookies()`](#resetcookies)
* Page context
    * [`$.window`](#window)

---

# Query

## `$(selector, context?)`

```ts
$(selector: string, context?: ParentNode): Element
```

Returns the first element in `context` that matches the CSS `selector`, like [`querySelector()`][querySelector].

| Parameter  | Type         | Description                                                                                                    |
| ---------- | ------------ | -------------------------------------------------------------------------------------------------------------- |
| `selector` | `string`     | A CSS selector.                                                                                                |
| `context`  | `ParentNode` | Where to search. Defaults to `document`. Anything without a `querySelector` method also falls back to `document`. |

**Returns** the matching `Element`.

**Throws** `DomNotFoundError` (a subclass of [`_.AdsBypasserError`](Core-module-reference#_adsbypassererror)) if nothing matches. Use this when the element must be there: the handler stops and the error is logged.

```js
const a = $('#skip-button');
await $.openLink(a.href);
```

## `$.$(selector, context?)`

```ts
$.$(selector: string, context?: ParentNode): Element | null
```

Same as [`$()`](#selector-context), but returns `null` instead of throwing. Use it for elements that may be missing.

```js
const img = $.$('img#main');
if (!img) {
  _.info('image not ready yet');
  return;
}
await $.openImage(img.src);
```

## `$.$$(selector, context?)`

```ts
$.$$(selector: string, context?: ParentNode): NodeList
```

Returns every element in `context` that matches `selector`, like [`querySelectorAll()`][querySelectorAll]. If nothing matches, the `NodeList` is empty. It never returns `null`.

The result works with [`_.find()`](Core-module-reference#_findcollection-fn) and [`_.forEach()`](Core-module-reference#_foreachcollection-fn), with `for...of`, and with `Array.from()`.

```js
const links = Array.from($.$$('a[href]'), (a) => a.href);
```

```js
const [, script] = _.find($.$$('script'), (s) =>
  s.textContent.includes('redirect') ? true : _.none,
);
```

## `$.searchFromScripts(pattern, context?)`

```ts
$.searchFromScripts(pattern: RegExp, context?: ParentNode): RegExpMatchArray | null
$.searchFromScripts(pattern: string, context?: ParentNode): string | null
```

Searches the `<script>` elements in `context` in document order and stops at the first one that matches.

| `pattern` type | Returns                                                                                   |
| -------------- | ----------------------------------------------------------------------------------------- |
| `RegExp`       | The result of `script.textContent.match(pattern)`, so index `0` is the whole match and `1..n` are the groups. |
| `string`       | The full `textContent` of the first script that contains `pattern`.                       |
| anything else  | `null`                                                                                    |

Returns `null` when no script matches.

> With the `g` flag, `String.prototype.match` returns all matches and no capture groups. Leave `g` off when you need groups.

```js
const m = $.searchFromScripts(/window\.location\.href\s*=\s*"([^"]+)"/);
if (m) {
  await $.openLink(m[1]);
}
```

```js
// Search a page fetched with AJAX
const html = await $.get('/download');
const doc = $.toDOM(html);
const code = $.searchFromScripts('var token', doc);
```

## `$.toDOM(rawHTML)`

```ts
$.toDOM(rawHTML: string): Document
```

Parses an HTML string into a detached `Document` using [`DOMParser`][DOMParser] with `text/html`. Scripts in it do not run. Pass the result as `context` to any `$` query function.

**Throws** `AdsBypasserError` if parsing fails.

```js
const html = await $.get('/go', { id: 123 });
const doc = $.toDOM(html);
const a = $('a#redirect', doc);
await $.openLink(a.href);
```

---

# Manipulate

## `$.remove(selector, context?)`

```ts
$.remove(selector: string, context?: ParentNode): void
```

Removes every element in `context` that matches `selector`. Does nothing if none match.

```js
$.remove('iframe, .overlay');
```

## `$.block(selector, context?)`

```ts
$.block(selector: string | ((node: Node) => boolean), context?: Node): void
```

Watches `context` (default `document`) with a [`MutationObserver`][MutationObserver] and removes unwanted nodes as the page adds them. Call it from `start()` to keep pop-ups or overlays from ever appearing.

| `selector` type | Behavior                                                                                       |
| --------------- | ---------------------------------------------------------------------------------------------- |
| `string`        | After every DOM mutation, runs [`$.remove(selector, context)`](#removeselector-context).       |
| `function`      | Called with each **newly added** node. Returning a truthy value removes that node.             |

Nodes that exist before the call are not touched. Use `$.remove()` for those. The observer cannot be stopped.

**Throws** `TypeError` if `selector` is neither a string nor a function.

```js
_.register({
  rule: { host: /^example\.com$/ },
  async start() {
    $.block('.ad-overlay');
    $.block((node) => node.tagName === 'IFRAME');
  },
});
```

## `$.removeAllTimer()`

```ts
$.removeAllTimer(): void
```

Clears every pending `setInterval` and `setTimeout` timer. Useful against countdown scripts that keep re-adding overlays or redirect you somewhere else.

---

# Location

## `$.url`

```ts
$.url: URL   // read-only getter
```

A [`URL`][URL] object for the current page (`window.location.href`).

Every access builds a **new** `URL`, so:

* it always reflects the current location, even after `history.pushState()`;
* changing the returned object changes nothing else: not the page location, and not what the next `$.url` returns.

If you read it several times, store it in a variable first.

```js
// https://example.com/out?url=https%3A%2F%2Ftarget.example&v=1
await $.openLink($.url.searchParams.get('url'));
// -> https://target.example
```

```js
const url = $.url;
const id = url.pathname.split('/').pop();
const token = url.searchParams.get('token');
```

```js
// Raw query string without the leading "?"
await $.openLink($.url.search.slice(1));
```

```js
// Build a URL on the same origin
const api = new URL('/api/link', $.url);
api.searchParams.set('id', id);
const text = await $.get(api.href);
```

> Prefer `$.url.searchParams.get(name)` to hand-written regexes on `location.search`, because it decodes percent-escapes and `+` for you.

---

# Navigate

## `$.openLink(url, options?)`

```ts
$.openLink(url: string, options?: {
  referer?: boolean,               // default: true
  post?: Record<string, string>,   // default: undefined
}): Promise<void>
```

Navigates the page to `url`. This is the usual last step of a link handler.

| Option    | Type                     | Default     | Description |
| --------- | ------------------------ | ----------- | ----------- |
| `referer` | `boolean`                | `true`      | `true`: navigates by clicking a generated `<a>`, so the browser sends `Referer`. `false`: calls `window.top.location.replace(url)`, which sends no referer and leaves no history entry. |
| `post`    | `Record<string, string>` | `undefined` | If set, submits a generated `<form method="post">` to `url` with one hidden field per key. `referer` is ignored. |

If `url` is not a non-empty string, it logs a warning and returns without navigating. Passing `null` from a failed lookup is therefore safe.

```js
await $.openLink($('a#skip').href);
```

```js
// The target rejects requests that carry a referer
await $.openLink(target, { referer: false });
```

```js
// Submit like a form
const form = $('form#continue');
await $.openLink(form.action, {
  post: { token: $('input[name=token]', form).value },
});
```

## `$.openImage(url, options?)`

```ts
$.openImage(url: string, options?: {
  replace?: boolean,   // default: false
  referer?: boolean,   // default: false
}): Promise<void>
```

Opens an image. Use it in image-host handlers instead of `$.openLink()`, because it respects the user's [[Runtime Configurations]].

| Option    | Type      | Default | Description |
| --------- | --------- | ------- | ----------- |
| `replace` | `boolean` | `false` | Stay on the page and replace the whole document with the image, instead of navigating. Useful when the image URL forces a download or has the wrong MIME type. |
| `referer` | `boolean` | `false` | Passed to `$.openLink()` when redirecting. |

Does nothing unless the user has enabled `redirect_image`. In `replace` mode it also applies the user's `align_center`, `scale_image`, and `change_background` settings.

`replace` mode waits for `DOMContentLoaded` and then rebuilds the document, which removes all page scripts, timers, and listeners. Some userscript managers stop serving GM APIs after that, so make any GM-backed calls (such as `$.get()`) **before** `openImage(..., { replace: true })`.

```js
await $.openImage($('img#main').src);
```

```js
await $.openImage($('img#main').src, { replace: true });
```

---

# AJAX

Both functions send the request through the userscript manager's `GM.xmlHttpRequest`, so they are **not** limited by CORS.

## `$.get(url, data?, headers?)`

```ts
$.get(url: string, data?: string | object, headers?: object): Promise<string>
```

Sends a `GET` request. `data` is serialized and appended to `url` as the query string. See [Request data and headers](#request-data-and-headers).

**Resolves** with the response body as text. **Rejects** with an [`AjaxError`](#ajaxerror) if the status is not `200` or the request fails.

```js
const text = await $.get('/frame', { frameinfo: { id: 123, number: 456 } });
// GET /frame?frameinfo%5Bid%5D=123&frameinfo%5Bnumber%5D=456
```

```js
const data = JSON.parse(await $.get('/api/link', { id }));
await $.openLink(data.url);
```

## `$.post(url, data?, headers?)`

```ts
$.post(url: string, data?: string | object, headers?: object): Promise<string>
```

Sends a `POST` request with `data` in the request body. The default `Content-Type` is `application/x-www-form-urlencoded; charset=UTF-8`. See [Request data and headers](#request-data-and-headers).

**Resolves** with the response body as text. **Rejects** with an [`AjaxError`](#ajaxerror) if the status is not `200` or the request fails.

```js
const text = await $.post('/ajax', {
  args: { lid: 123, oid: 456 },
  opt: 'make_log',
});
// body: args%5Blid%5D=123&args%5Boid%5D=456&opt=make_log
```

```js
// JSON body
const text = await $.post('/api/resolve', { id: 42 }, {
  'Content-Type': 'application/json',
});
const { url } = JSON.parse(text);
```

## Request data and headers

**`data`** is encoded according to the request's `Content-Type`:

| `Content-Type` contains        | `data` is sent as |
| ------------------------------ | ----------------- |
| `json`                         | `JSON.stringify(data)` |
| `multipart`                    | `FormData`. Nested keys become `a[b]`, arrays become `a[]`. |
| anything else (and all `GET`s) | URL-encoded query string. Nested objects become `a[b]=…`. |

A string `data` is sent as-is. `null` and non-object values are ignored.

**`headers`** is a plain object. These headers are always set to match the current page, and **cannot be overridden** with other values:

| Header             | Value                                |
| ------------------ | ------------------------------------ |
| `Host`             | host of `url` (or the current host)  |
| `Origin`           | `location.origin`                    |
| `Referer`          | `location.href`                      |
| `X-Requested-With` | `XMLHttpRequest`                     |

To leave one of these headers out, set it to [`_.none`](Core-module-reference#_none):

```js
await $.get(url, null, { Referer: _.none, 'X-Requested-With': _.none });
```

## `AjaxError`

What `$.get()` and `$.post()` reject with. It extends [`_.AdsBypasserError`](Core-module-reference#_adsbypassererror). The class is not exported, so check `error.name` to detect it.

| Property   | Type     | Description                     |
| ---------- | -------- | ------------------------------- |
| `name`     | `string` | `'AjaxError'`                   |
| `message`  | `string` | `'<METHOD> <url> got <status>'` |
| `method`   | `string` | HTTP method                     |
| `url`      | `string` | Request URL                     |
| `data`     | `any`    | Encoded request body            |
| `headers`  | `object` | Request headers actually sent   |
| `status`   | `number` | HTTP status code                |
| `response` | `string` | Response body                   |

```js
try {
  await $.get('/api/link');
} catch (e) {
  if (e.name === 'AjaxError' && e.status === 404) {
    _.warn('link expired');
    return;
  }
  throw e;
}
```

---

# Cookie

These functions work on `document.cookie` for the current page.

## `$.getCookie(key)`

```ts
$.getCookie(key: string): string | null
```

Returns the value of the cookie named `key`, or `null` if it is not set. The value is returned as stored, not URL-decoded.

```js
const token = $.getCookie('token');
```

## `$.setCookie(key, value)`

```ts
$.setCookie(key: string, value: string): void
```

Sets cookie `key` to `value` with `path` set to the current `location.pathname`. `value` is not encoded, so encode it yourself (for example with `encodeURIComponent`) if it may contain `;`, `,`, or spaces.

```js
$.setCookie('ageVerified', '1');
location.reload();
```

## `$.resetCookies()`

```ts
$.resetCookies(): void
```

Expires every cookie visible to the page. It tries the current host, the host without `www.`, and the root domain, with and without `path=/`.

---

# Page context

## `$.window`

```ts
$.window: Window
```

The **page's** `window` (`unsafeWindow`), as opposed to the userscript sandbox's. Use it to read variables the page defines or to call the page's functions.

```js
const target = $.window.redirectUrl;
await $.openLink(target);
```

```js
// Overwrite a page function
$.window.showAds = () => {};
```

In Firefox, under userscript managers with strict sandboxing (Greasemonkey, for example), page scripts cannot use objects or functions created in the sandbox. `$.window` hides this by structured-cloning (`cloneInto` / `exportFunction`) any value you assign or pass through it. Tampermonkey, Violentmonkey, and other browsers need no cloning and get the raw `unsafeWindow`.

In short, **always use `$.window` instead of `unsafeWindow`**.

```js
// May fail in Firefox + Greasemonkey: the page can't touch these objects
unsafeWindow.callback([1, 2, 3], { a: 'b' });

// Works everywhere
$.window.callback([1, 2, 3], { a: 'b' });
```

[querySelector]: https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector
[querySelectorAll]: https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll
[DOMParser]: https://developer.mozilla.org/en-US/docs/Web/API/DOMParser
[MutationObserver]: https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver
[URL]: https://developer.mozilla.org/en-US/docs/Web/API/URL
