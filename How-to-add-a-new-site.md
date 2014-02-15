Scripts of each site are placed in `src/sites`.

To add a new script, place `example.js` into this directory (note: your file should be placed in `src/sites/example.js`).

For example:

```javascript
$.register({
  rule: {
    host: /example\.com$/,
  },
  ready: function () {
    'use strict';

    var a = $('#skip');
    $.openLink(a.href);
  },
});
```

When you register a new handler for this site, **NoPicAds** provides two convenient modules, `_` and `$`, for writing less code.

You should register handler by `$.register`, which takes an object as an argument. In this example, we give it two properties: `rule` and `ready`.

`rule` describes how to match this site. In this example, it is an object with `host` property, which means that `location.hostname` must match the given regular expression.

`ready` describes what actions should be done when the matched page has been parsed. You could use `$` to grab HTML element on the page. `$` supports CSS3 selector.

Once you find out the URL you want, you could use `$.openLink` to redirect to the URL.

### Avoid name conflict

You can register two or more handlers in one file.
But if you need to define new variable outside the handlers, wrap them into a function scope.

For example:

```javascript
(function () {
  'use strict';

  function commonRunner () {
    // do something
  }

  $.register({
    rule: /first pattern/,
    ready: commonRunner,
  });

  $.register({
    rule: /second pattern/,
    ready: commonRunner,
  });
})();
```

## Build and test

To build (combine) these script files, you will need [Node.js] and [npm].

Once you are ready, install `grunt-cli` by `npm`:

```plain
# npm install -g grunt-cli
```

Then use `npm` to install **NoPicAds**'s dependency:

```plain
$ npm install
```

Now you can use `grunt` command to build **NoPicAds**:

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


[Node.js]: http://nodejs.org/
[npm]: https://npmjs.org/
