---
title: "numericalHessian"
---

> **numericalHessian**(`f`, `x`, `options?`): `number`[][]

Defined in: [numdiff.js:83](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/numdiff.js#L83)

Approximate the Hessian of a scalar function by central finite differences.

Per-component step h_j = step * max(1, |x_j|).

## Parameters

### f

(`x`) => `number`

Scalar function

### x

`number`[]

Point of length n

### options?

#### step?

`number`

Relative step size

## Returns

`number`[][]

n-by-n symmetric Hessian
