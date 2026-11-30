---
title: "makeBoundsTransform"
---

> **makeBoundsTransform**(`bounds`, `n`): `object`

Defined in: [bounds.js:41](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/bounds.js#L41)

Build the transform between bounded parameters and unbounded internal ones, or null when every parameter is free.

Both bounds: `ext = lo + (hi - lo) * (sin(int) + 1) / 2`; lower only:
`ext = lo - 1 + sqrt(int^2 + 1)`; upper only: `ext = hi + 1 - sqrt(int^2 + 1)`.
This is MINUIT's transform; `minimize`, `leastSquares` and `curveFit` use
it for their `bounds`.

## Parameters

### bounds

\[`number`, `number`\][]

Per-parameter
  [lo, hi]; null/undefined/±Infinity mean unbounded on that side

### n

`number`

Number of parameters

## Returns

`object`

`toInternal` first clamps a point on or past a bound to just inside it;
  `dExtDInt` is d ext_i / d int_i at an internal point

### clamp

> **clamp**: (`xExt`) => `number`[]

#### Parameters

##### xExt

`number`[]

#### Returns

`number`[]

### dExtDInt

> **dExtDInt**: (`xInt`) => `number`[]

#### Parameters

##### xInt

`number`[]

#### Returns

`number`[]

### toExternal

> **toExternal**: (`xInt`) => `number`[]

#### Parameters

##### xInt

`number`[]

#### Returns

`number`[]

### toInternal

> **toInternal**: (`xExt`) => `number`[]

#### Parameters

##### xExt

`number`[]

#### Returns

`number`[]

## Throws

if `bounds.length !== n` or a lower bound is not below its upper
