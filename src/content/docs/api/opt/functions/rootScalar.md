---
title: "rootScalar"
---

> **rootScalar**(`f`, `options?`): `object`

Defined in: [scalar.js:575](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/scalar.js#L575)

Find a root of a univariate function inside a sign-changing bracket.

## Parameters

### f

(`x`) => `number`

Function

### options?

#### bracket

`number`[]

[a, b] with f(a) and f(b) of opposite
  signs (required)

#### maxIter?

`number`

Maximum iterations

#### method?

`"brent"` \| `"bisect"`

Brent-Dekker or
  bisection; case-insensitive

#### rTol?

`number`

Relative tolerance on x

#### xTol?

`number`

Absolute tolerance on x

## Returns

`object`

`fevals` is a deprecated alias of `nfev`; `success` equals `converged`

### converged

> **converged**: `boolean`

### fevals

> **fevals**: `number`

### fx

> **fx**: `number`

### iterations

> **iterations**: `number`

### nfev

> **nfev**: `number`

### success

> **success**: `boolean`

### x

> **x**: `number`

## Throws

if f(a) and f(b) have the same sign, or f is not finite

## Example

```ts
rootScalar(Math.cos, { bracket: [1, 2] }).x; // 1.5707963267948966
```
