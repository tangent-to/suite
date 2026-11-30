---
title: "gradientDescent"
---

> **gradientDescent**(`f`, `x0`, `options?`): `object`

Defined in: [gradient.js:152](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/gradient.js#L152)

Minimize a function by plain gradient descent, with optional backtracking line search.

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

#### lineSearch?

`boolean`

Backtracking (Armijo) line search
  in place of the fixed learning rate

#### maxIter?

`number`

Maximum iterations

#### tol?

`number`

Convergence tolerance on the gradient norm

#### verbose?

`boolean`

Log progress every 100 iterations

## Returns

`object`

`history.learningRate` holds the step size used at each iteration

### converged

> **converged**: `boolean`

### fx

> **fx**: `number`

### history

> **history**: `object`

#### history.gradNorm

> **gradNorm**: `number`[]

#### history.learningRate

> **learningRate**: `number`[]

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
