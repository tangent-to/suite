---
title: "strongWolfeLineSearch"
---

> **strongWolfeLineSearch**(`evaluate`, `x`, `p`, `f0`, `g0`, `options?`): `object`

Defined in: [linesearch.js:58](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/linesearch.js#L58)

Find a step along direction p from x that satisfies the strong Wolfe conditions.

## Parameters

### evaluate

(`x`) => `object`

Objective and gradient

### x

`number`[]

Starting point

### p

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

Descent direction (g0'p must be < 0)

### f0

`number`

f(x)

### g0

`ArrayLike`\<`number`\>

gradient at x

### options?

#### c1?

`number`

Sufficient-decrease constant

#### c2?

`number`

Curvature constant

#### maxIter?

`number`

Bracketing iterations

#### t0?

`number`

Initial step

#### tMax?

`number`

Maximum step

## Returns

`object`

The step `t`, and f and its gradient at `xNew = x + t * p`; on failure,
  `t = 0` and the starting values

### fevals

> **fevals**: `number`

### fx

> **fx**: `number`

### gradient

> **gradient**: `ArrayLike`\<`number`\>

### success

> **success**: `boolean`

### t

> **t**: `number`

### xNew

> **xNew**: `number`[]
