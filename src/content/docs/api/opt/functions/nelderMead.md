---
title: "nelderMead"
---

> **nelderMead**(`f`, `x0`, `options?`): `object`

Defined in: [neldermead.js:41](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/neldermead.js#L41)

Minimize a function using the Nelder-Mead downhill simplex method.

Stops when the simplex's f spread is below `fTol` and its best two
vertices are within `xTol` in every coordinate.

## Parameters

### f

(`x`) => `number` \| \{ `loss`: `number`; \} \| \{ `value`: `number`; \}

Objective;
  a returned gradient is ignored

### x0

`number`[]

Initial parameters

### options?

#### chi?

`number`

Expansion coefficient

#### fTol?

`number`

Convergence tolerance on f spread across the simplex

#### history?

`boolean`

Record {x, fx, simplex} per iteration

#### maxIter?

`number`

Maximum iterations, n = x0.length

#### nonZeroDelta?

`number`

Relative perturbation for nonzero x0 entries

#### psi?

`number`

Contraction coefficient

#### rho?

`number`

Reflection coefficient

#### sigma?

`number`

Reduction (shrink) coefficient

#### tol?

`number`

Alias of `fTol`, read when `fTol` is not given

#### xTol?

`number`

Convergence tolerance on x spread across the simplex

#### zeroDelta?

`number`

Absolute perturbation for zero x0 entries

## Returns

`object`

`fevals` is a deprecated alias of `nfev`; `success` equals `converged`

### converged

> **converged**: `boolean`

### fevals

> **fevals**: `number`

### fx

> **fx**: `number`

### history?

> `optional` **history?**: `object`[]

### iterations

> **iterations**: `number`

### nfev

> **nfev**: `number`

### success

> **success**: `boolean`

### x

> **x**: `number`[]
