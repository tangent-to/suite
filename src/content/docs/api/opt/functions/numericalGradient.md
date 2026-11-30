---
title: "numericalGradient"
---

> **numericalGradient**(`f`, `x`, `options?`): `number`[]

Defined in: [numdiff.js:16](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/numdiff.js#L16)

Approximate the gradient of a scalar function by central finite differences.

## Parameters

### f

(`x`) => `number`

Scalar function

### x

`number`[]

Point at which to evaluate the gradient

### options?

#### h?

`number`

Absolute step size

## Returns

`number`[]

Gradient approximation

## Example

```ts
numericalGradient(([a, b]) => a * a + 3 * b, [1, 2]); // ≈ [2, 3]
```
