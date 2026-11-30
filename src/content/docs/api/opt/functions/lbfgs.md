---
title: "lbfgs"
---

> **lbfgs**(`f`, `x0`, `options?`): `object`

Defined in: [lbfgs.js:45](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/lbfgs.js#L45)

Minimize a function with L-BFGS.

## Parameters

### f

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective: a number, or with its gradient as `{loss, gradient}` or
  `{value, gradient}`

### x0

`number`[]

Initial parameters

### options?

#### c1?

`number`

Line search sufficient-decrease constant

#### c2?

`number`

Line search curvature constant

#### fTol?

`number`

Relative function-decrease tolerance

#### grad?

(`x`) => `number`[]

Gradient when `f` returns
  a number; central differences otherwise

#### h?

`number`

Finite-difference step, without a gradient

#### maxIter?

`number`

Maximum iterations

#### memory?

`number`

Number of curvature pairs kept

#### tol?

`number`

Convergence tolerance on the gradient norm

#### verbose?

`boolean`

Log progress every 10 iterations

## Returns

`object`

`converged` is false if the line search fails; `fevals` is a deprecated
  alias of `nfev`; `success` equals `converged`

### converged

> **converged**: `boolean`

### fevals

> **fevals**: `number`

### fx

> **fx**: `number`

### history

> **history**: `object`

#### history.gradNorm

> **gradNorm**: `number`[]

#### history.loss

> **loss**: `number`[]

### iterations

> **iterations**: `number`

### nfev

> **nfev**: `number`

### success

> **success**: `boolean`

### x

> **x**: `number`[]
