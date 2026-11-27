---
title: "splitValueAndGrad"
---

> **splitValueAndGrad**(`vg`): `object`

Defined in: [api.js:277](https://github.com/tangent-to/grad/blob/8b4e481ae5f070374365cc7d58eb647f6c413bca/src/api.js#L277)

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
