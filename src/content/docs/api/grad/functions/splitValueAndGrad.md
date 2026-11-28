---
title: "splitValueAndGrad"
---

> **splitValueAndGrad**(`vg`): `object`

Defined in: [api.js:281](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/api.js#L281)

Split any `(x) => { value, gradient }` function into the separate value and
gradient functions a `(fn, gradFn)` API takes, sharing one evaluation
between them exactly as [valueAndGradFns](valueAndGradFns.md) does. For a function that
already exists, such as one rebuilt by [compileFromJSON](compileFromJSON.md).

## Parameters

### vg

(`x`) => `object`

## Returns

`object`

### gradient

> **gradient**: (`x`) => `any`

#### Parameters

##### x

`any`

#### Returns

`any`

### value

> **value**: (`x`) => `number`

#### Parameters

##### x

`any`

#### Returns

`number`
