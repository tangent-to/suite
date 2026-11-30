---
title: "momentumDescent"
---

> **momentumDescent**(`f`, `x0`, `options?`): `object`

Defined in: [gradient.js:182](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/gradient.js#L182)

Minimize a function by gradient descent with momentum.

## Parameters

### f

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective: a number, or with its gradient as `{loss, gradient}` or
  `{value, gradient}`

### x0

`number`[]

Initial parameters

### options?

#### grad?

(`x`) => `number`[]

Gradient when `f` returns
  a number; central differences otherwise

#### h?

`number`

Finite-difference step, without a gradient

#### learningRate?

`number`

Step size

#### maxIter?

`number`

Maximum iterations

#### momentum?

`number`

Momentum coefficient

#### tol?

`number`

Convergence tolerance on the gradient norm

#### verbose?

`boolean`

Log progress every 100 iterations

## Returns

`object`

### converged

> **converged**: `boolean`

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
