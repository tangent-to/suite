---
title: "Rng"
---

Defined in: [index.js:69](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L69)

## Properties

### float

> **float**: () => `number`

Defined in: [index.js:70](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L70)

uniform in [0, 1), 53-bit resolution

#### Returns

`number`

***

### getState

> **getState**: () => [`RngState`](RngState.md)

Defined in: [index.js:74](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L74)

its position, as JSON data

#### Returns

[`RngState`](RngState.md)

***

### int

> **int**: () => `number`

Defined in: [index.js:71](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L71)

uniform unsigned 32-bit integer

#### Returns

`number`

***

### normal

> **normal**: () => `number`

Defined in: [index.js:72](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L72)

standard normal draw

#### Returns

`number`

***

### seed

> **seed**: `number`

Defined in: [index.js:73](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L73)

the seed it was created with

***

### setState

> **setState**: (`state`) => `void`

Defined in: [index.js:75](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L75)

move to a position from `getState`, of this
  or another generator; throws on anything else

#### Parameters

##### state

[`RngState`](RngState.md)

#### Returns

`void`
