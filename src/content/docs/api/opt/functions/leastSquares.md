---
title: "leastSquares"
---

> **leastSquares**(`spec?`): `object`

Defined in: [leastsq.js:174](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/leastsq.js#L174)

Minimize a sum of squared residuals, 0.5 * sum(r(p)^2), with Levenberg-Marquardt.

## Parameters

### spec?

#### bounds?

\[`number`, `number`\][]

Per-parameter
  [lo, hi] box bounds (MINUIT transform; null/±Infinity for unbounded sides)

#### fScale?

`number`

Residual scale at which the robust losses
  start to flatten (scipy's f_scale)

#### fTol?

`number`

Relative cost reduction on an accepted step

#### gTol?

`number`

Inf-norm of the gradient J^T r

#### history?

`boolean`

Record {cost, lambda} per accepted iteration

#### jacobian?

(`p`) => `number`[][]

m-by-n Jacobian of
  the residuals; central finite differences otherwise

#### lambda0?

`number`

Initial damping

#### lambdaDown?

`number`

Damping decrease factor on acceptance

#### lambdaUp?

`number`

Damping increase factor on rejection

#### loss?

`"linear"` \| `"huber"` \| `"soft_l1"` \| `"cauchy"`

Robust
  losses down-weight outliers (IRLS, scipy least_squares semantics)

#### maxIter?

`number`

Maximum accepted iterations

#### residuals

(`p`) => `number`[]

Residual vector, length m

#### x0

`number`[]

Initial parameters of length n

#### xTol?

`number`

Max relative step component on an accepted step

## Returns

`object`

`fx` is the cost, 0.5 * sum(r^2) (with a robust loss, 0.5 * fScale^2 *
  sum(rho)); `residuals` are at `x`; `bounded` is set with `bounds`

### bounded?

> `optional` **bounded?**: `boolean`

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

### residuals

> **residuals**: `number`[]

### x

> **x**: `number`[]

## Example

```ts
const r = leastSquares({
  residuals: ([a, b]) => [10 * (b - a * a), 1 - a],
  x0: [-1.2, 1],
});
r.x;  // ≈ [1, 1]
r.fx; // ≈ 0
```
