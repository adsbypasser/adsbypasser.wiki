This is the core module, provides some useful basic feature.

# Table Of Contents

* [Classes](Core-module-reference#classes)
    - [`_.AdsBypasserError`](Core-module-reference#_adsbypassererror)
        + [Constructors](Core-module-reference#constructors)
            * [`_.AdsBypasserError()`](Core-module-reference#_adsbypassererrormessage)
        + [Properties](Core-module-reference#properties)
            * [`super`](Core-module-reference#super-function-static)
            * [`name`](Core-module-reference#name-string)
            * [`message`](Core-module-reference#message-string)
* [Functions](Core-module-reference#functions)
    - [`_.C()`](Core-module-reference#_ccollection-collectionproxy)
    - [`_.T()`](Core-module-reference#_ttemplate-function)
    - [`_.P()`](Core-module-reference#_pcallback--function)
    - [`_.parseJSON()`](Core-module-reference#_parsejsonjson-object)
    - [`_.isString()`](Core-module-reference#_isstringvalue-boolean)
    - [`_.wait()`](Core-module-reference#_waitmsdelay-promise)
    - [`_.try()`](Core-module-reference#_trymsdelay-fn-promise)
    - [`_.nop()`](Core-module-reference#_nop-void)
    - [`_.none`](Core-module-reference#_none-object)
    - [`_.info()`](Core-module-reference#_info-void)
    - [`_.warn()`](Core-module-reference#_warn-void)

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

#### `super` {Function} *static*

This property keeps super class.
If `super` is `null`, this means the class is not a subclass.

#### `name` {String}

The name of this exception.

#### `message` {String}

The error message.

# Functions

## `_.C(collection)` {CollectionProxy}

`collection` can be an object or an array-like object (e.g.: `NodeList`). This function will return `CollectionProxy`, which provides collection utilities.

## `_.T(template)` {Function}

Compile `template` to a template function. You can use `'{index}'` or `'{key}'` as placeholder.

Example:

```javascript
var t = _.T('{0} is {1}');
t(1, 'one');
// '1 is one'
t = _.T('{name} is {gender}');
t({name: 'Bob', gender: 'male'});
// 'Bob is male'
```

## `_.P(callback, [...])` {Function}

`_.P` returns a new function that partially applies arguments on `callback`.

Example:

```javascript
function sum3 (a, b, c) {
  return a + b + c;
}
var sum1 = _.P(sum3, 1, 2);
sum1(3);
// same as sum3(1, 2, 3)
```

## `_.parseJSON(json)` {Object}

Just like `JSON.parse`, but instead of throwing an exception, it returns `_.none` when it failed to parse JSON.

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

## `_.try(msDelay, fn)` {Promise}

Calls `fn` every `msDelay` milliseconds, until the return value of `fn` is not `_.none`, resolves with the returned value.

Example:

```javascript
_.try(500, function () {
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

`_.info` is a wrapper of `console.info` and adds `'NoPicAds: '` in front of the message.

## `_.warn([...])` {void}

`_.warn` is a wrapper of `console.warn` and adds `'NoPicAds: '` in front of the message.
