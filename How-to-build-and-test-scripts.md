To build (combine) these script files, you will need [Node.js] and [npm].

Once you are ready, install `grunt-cli` by `npm`:

```plain
# npm install -g grunt-cli
```

Then use `npm` to install **AdsBypasser**'s dependency:

```plain
$ npm install
```

Now you can use `grunt` command to build **AdsBypasser**:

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

Running "adsbypasser" (concat) task
File "dest/adsbypasser.user.js" created.

Done, without errors.
```

The file `dest/adsbypasser.user.js` is what you need, you can now install this script into your browser and make some test.


[Node.js]: http://nodejs.org/
[npm]: https://npmjs.org/
