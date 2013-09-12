Scripts of each site are placed in `src/sites`.

You could add a new script, say `example.js`, into this directory (i.e.: your file should place in `src/sites/example.js`).

For example:

```javascript
// ==UserScript==
// @match          http://*.example.com/*
// ==/UserScript==

$.register({
  rule: {
    host: /example.com$/,
  },
  run: function () {
    'use strict';

    var i = $('#image');
    $.redirect(i.src);
  },
});

// ex: ts=2 sts=2 sw=2 et
// sublime: tab_size 2; translate_tabs_to_spaces true; detect_indentation false; use_tab_stops true;
// kate: space-indent on; indent-width 2;
```

I'll explain each part in following sections.

## Metadata block

```javascript
// ==UserScript==
// @match          http://*.example.com/*
// ==/UserScript==
```

This block is necessary, and just same as a normal userscript. But you should only use `@include`, `@exclude` and `@match` here.

`@include` and `@match` are similar, both supports wildcard character `*`. But they still have special features so they can not replace each other.

### `@match`

The wildcard matching rule is more strict than `@include` (see [Match Patterns - Google Chrome]).
If you want to use wildcard match, you should use `@match`.

### `@include`

Though `@include`'s wildcard matching is more lenient than `@match`, but `@include` has a more powerful feature -- it supports **regular expression**:

```javascript
// @include /https?://.+\.example\.com/.+/
```

Note `/` don't need to be escaped.

If you have many `@match` and `@exclude` in conjunction, you should use `@include` instead.

## Script

```javascript
$.register({
  rule: {
    host: /example.com$/,
  },
  run: function () {
    'use strict';

    var i = $('#image');
    $.redirect(i.src);
  },
});
```

You need to register a new handler for this site. NoPicAds provides two convenient modules: `_` and `$`, to support you to write less, do more.

You should register handler by `$.register`. `$.register` accepts an object, which has two properties: `rule` and `run`.

`rule` is an object, which at least have one of these six properties: `scheme`, `host`, `port`, `path`, `query` and `hash`. Each property is a `Regexp`, which is used to match each component in `window.location`.

In this example we only provide `host` property, and this is almost all you need for most sites.

`run` is a function, which describes what actions should be done in this page. You could use `$` to grab HTML element on the page. `$` supports CSS3 selector.

Once you find out the URL you want, you could use `$.redirect` to redirect to the URL.

### Avoid name conflict

Of course you can register two or more handlers in a file.
But if you need to define new variable outside the handlers, please wrap them into a function scope.

```javascript
(function () {
  'use strict';

  function commonRunner () {
    // do something
  }

  $.register({
    rule: /first pattern/,
    run: commonRunner,
  });

  $.register({
    rule: /second pattern/,
    run: commonRunner,
  });
})();
```

## Modeline (optional)

```javascript
// ex: ts=2 sts=2 sw=2 et
// sublime: tab_size 2; translate_tabs_to_spaces true; detect_indentation false; use_tab_stops true;
// kate: space-indent on; indent-width 2;
```

This part is optional. Just some editor directives to keep indention settings.

## Build and test

To build (combine) these script files, you will need [Node.js] and [npm]. There are tons of tutorials teach you how to install them, so I will not explain here.

Once you are ready, please install `grunt-cli` by `npm`:

```plain
# npm install -g grunt-cli
```

Then use `npm` to install NoPicAds dependency by project:

```plain
$ npm install
```

Now you can use `grunt` command to build NoPicAds:

```plain
$ grunt
```

You will see some message like this:

```plain
Running "clean:0" (clean) task
Cleaning dest...OK

Running "sites:split" (sites) task

Running "sites:strip" (sites) task

Running "concat:metadata" (concat) task
File "dest/metadata.js" created.

Running "concat:script" (concat) task
File "dest/script.js" created.

Running "concat:nopicads" (concat) task
File "dest/nopicads.user.js" created.

Done, without errors.
```

The file `dest/nopicads.user.js` is what you need, you can now install this script into your browser and make some test.


[Match Patterns - Google Chrome]: http://developer.chrome.com/extensions/match_patterns.html
[Node.js]: http://nodejs.org/
[npm]: https://npmjs.org/
