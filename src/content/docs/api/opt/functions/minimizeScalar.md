---
title: "minimizeScalar"
---

> **minimizeScalar**(`f`, `options?`): `object`

Defined in: [scalar.js:341](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/scalar.js#L341)

Minimize a univariate function.

## Parameters

### f

(`x`) => `number`

Objective

### options?

#### bracket?

`number`[]

[a, b] to auto-bracket
  from (downhill), or a full bracketing triple [a, b, c] with f(b) <= f(a), f(b) <= f(c)

#### maxIter?

`number`

Maximum iterations

#### method?

`"brent"` \| `"golden"`

Brent's method or
  golden-section search; case-insensitive

#### xTol?

`number`

Relative tolerance on x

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

if no minimum can be bracketed (f monotonic or unbounded below)

## Example

```ts
minimizeScalar(Math.cos, { bracket: [2, 4] }).x; // 3.14159265441603
```
