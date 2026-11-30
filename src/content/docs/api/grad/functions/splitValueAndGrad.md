---
title: "splitValueAndGrad"
---

> **splitValueAndGrad**(`vg`): `object`

Defined in: [api.js:283](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/api.js#L283)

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
