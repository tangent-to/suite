---
title: "backtrackingLineSearch"
---

> **backtrackingLineSearch**(`evaluate`, `x`, `gradient`, `currentLoss`): `number`

Defined in: [gradient.js:36](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/gradient.js#L36)

Find a step size along the negative gradient by backtracking until the Armijo condition holds.

Starts at step 1 and multiplies it by 0.8 until
`f(x - t * g) <= f(x) - 0.3 * t * |g|^2`, trying 20 steps; returns 0.8^20
if none passes.

## Parameters

### evaluate

(`x`) => `object`

Objective, as `{loss}`

### x

`number`[]

Current point

### gradient

`ArrayLike`\<`number`\>

Gradient at x

### currentLoss

`number`

Loss at x

## Returns

`number`

Step size
