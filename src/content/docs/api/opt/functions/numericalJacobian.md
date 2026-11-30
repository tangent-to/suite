---
title: "numericalJacobian"
---

> **numericalJacobian**(`f`, `x`, `options?`): `number`[][]

Defined in: [numdiff.js:45](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/numdiff.js#L45)

Approximate the Jacobian of a vector-valued function by central finite differences.

Per-component step h_j = step * max(1, |x_j|).

## Parameters

### f

(`x`) => `ArrayLike`\<`number`\>

Function returning m values

### x

`number`[]

Point of length n

### options?

#### step?

`number`

Relative step size

## Returns

`number`[][]

m-by-n Jacobian, `J[i][j] = d f_i / d x_j`
