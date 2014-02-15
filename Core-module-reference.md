# `_` Module

This is the core module, provides some useful basic feature.

## Table Of Contents

* [Classes](Core-module-reference#classes)
    - [`_.NoPicAdsError`](Core-module-reference#_nopicadserror)
        + [Constructors](Core-module-reference#constructors)
            * [`_.NoPicAdsError()`](Core-module-reference#_nopicadserrormessage)
        + [Properties](Core-module-reference#properties)
            * [`super`](Core-module-reference#super-function-static)
            * [`name`](Core-module-reference#name-string)
            * [`message`](Core-module-reference#message-string)
        + [Methods](Core-module-reference#methods)
            * [`extend()`](Core-module-reference#extendprotoprops-staticprops-function-static)
    - [`CollectionProxy`](Core-module-reference#collectionproxy)
        + [Methods](Core-module-reference#methods-1)
            * [`each()`](Core-module-reference#eachcallback-collectionproxy)
            * [`find()`](Core-module-reference#findcallback-any)
            * [`all()`](Core-module-reference#allcallback-boolean)
            * [`map()`](Core-module-reference#mapcallback-array)
* [Functions](Core-module-reference#functions)
    - [`_.C()`](Core-module-reference#_ccollection-collectionproxy)
    - [`_.T()`](Core-module-reference#_ttemplate-function)
    - [`_.P()`](Core-module-reference#_pcallback--function)
    - [`_.nop()`](Core-module-reference#_nop-void)
    - [`_.info()`](Core-module-reference#_info-void)
    - [`_.warn()`](Core-module-reference#_warn-void)

## Classes

### `_.NoPicAdsError`

This is the basic exception class.

It keeps call stack information and provides convenient class inheritance method to create new exception class.

Example:

```javascript
function Method () {
  // ...
  throw new _.NoPicAdsError('catch me if you can');
  // ...
}
```

#### Constructors

##### `_.NoPicAdsError(message)`

Creates an exception class.
`message` is the error message.
Subclasses should chain this constructor.

#### Properties

##### `super` {Function} *static*

This property keeps super class.
If `super` is `null`, means this class is not a subclass.

##### `name` {String}

The name of this exception.

##### `message` {String}

The error message.

#### Methods

##### `extend(protoProps, [staticProps])` {Function} *static*

Use this method to create a subclass.

`protoProps` is an object, describes the prototype of new class. Must have `name` and `constructor` property.

`staticProps` is an object, describes static properties of new class.

Example:

```javascript
var NewError = _.NoPicAdsError.extend({
  name: 'NewError',
  constructor: function (msg) {
    // must chain constructor
    NewError.super.constructor.call(this, msg);
  },
});

function Method () {
  // ...
  throw new NewError('some error message');
  // ...
}
```

### `CollectionProxy`

This class abstracts collection algorithm for `Object` and `Array`. The constructor is private, you should use `_.C()` to create one.

#### Methods

##### `each(callback)` {CollectionProxy}

Iterate each item in the collection. `callback` accepts three arguments: `value`, `key` and `self`. This method will return CollectionProxy itself, so you can chain methods.

Example:

```javascript
_.C({a: 1, b: 2, c: 3}).each(function (v, k) {
  console.info(k, v);
});
// a 1
// b 2
// c 3
```

##### `find(callback)` {any}

Finds first element in the array pass the test implemented by the provided function. `callback` accepts three arguments: `value`, `key` and `self`. `find()` will return matched element.

Example:

```javascript
var r = _.C([1, 2, 3]).find(function (v) {
  return v === 2;
});
// r === 2
```

##### `all(callback)` {Boolean}

Tests whether all elements in the array pass the test implemented by `callback`. `callback` accepts three arguments: `value`, `key` and `self`.

Example:

```javascript
var r = _.C([2, 4, 6]).all(function (v) {
  return v % 2 === 0;
});
// r is true
```

##### `map(callback)` {Array}

Creates a new array with the results of calling `callback` on every element in this array. `callback` accepts three arguments: `value`, `key` and `self`.

Example:

```javascript
var a = _.C({a: 1, b: 2}).map(function (v, k) {
  return k + '=' + v;
});
// ['a=1', 'b=2']
```

## Functions

### `_.C(collection)` {CollectionProxy}

`collection` can be an object or an array-like object (e.g.: `NodeList`). Will return a `CollectionProxy` object, which provides collection utilities.

### `_.T(template)` {Function}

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

### `_.P(callback, [...])` {Function}

Partially apply arguments on `callback`.

Example:

```javascript
function sum3 (a, b, c) {
  return a + b + c;
}
var sum1 = _.P(sum3, 1, 2);
sum1(3);
// same as sum3(1, 2, 3)
```

### `_.nop([...])` {void}

A function accepts any argument and does nothing.

### `_.info([...])` {void}

A wrapper of `console.info`, but add `'NoPicAds: '` in front of the message.

### `_.warn([...])` {void}

A wrapper of `console.warn`, but add `'NoPicAds: '` in front of the message.
