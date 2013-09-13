# `_` Module

This is the core module, provides some useful basic feature.

## `_.NoPicAdsError` Class

This is the basic exception class.

It keeps call stack information, and provides convenient class inheritance method to create new exception class.

Example:

```javascript
function Method () {
  // ...
  throw new _.NoPicAdsError('catch me if you can');
  // ...
}
```

### Constructors

#### `_.NoPicAdsError(message)`

##### Parameters

* **message** *String*

    error message

### Methods

#### `extend(protoProps, staticProps)` *static*

##### Parameters

* **protoProps** *Object*

    Describes the prototype of new class. Must have `name` and `constructor` property.

* **staticProps** *Object*

    Describes static properties of new class. Must not have `super` property.

Use this method to inherit a new class.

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

### Properties

#### `super` Function *static*

This property keeps super class.

#### `name` String

The name of this exception.

#### `message` String

The error message.
