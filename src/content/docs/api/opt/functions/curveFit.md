---
title: "curveFit"
---

> **curveFit**(`spec?`): `object`

Defined in: [leastsq.js:378](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/leastsq.js#L378)

Fit a model to (x, y) data by least squares, scipy.optimize.curve_fit style.

The residuals are `y[i] - model(x[i], params)`; the keys after `p0` go to
`leastSquares`. `cov` is `inv(J^T J) * s^2` with `s^2 = 2 * fx / (m - n)`;
it and `stdErr` are NaN with a robust loss, with no more data than
parameters, or when `J^T J` is singular.

## Parameters

### spec?

#### bounds?

\[`number`, `number`\][]

Per-parameter
  [lo, hi] box bounds, null/±Infinity for an open side

#### fScale?

`number`

Residual scale for the robust losses

#### fTol?

`number`

Relative cost reduction on an accepted step

#### gTol?

`number`

Inf-norm of the gradient J^T r

#### jacobian?

(`p`) => `number`[][]

m-by-n Jacobian of
  the residuals, which is minus the model's; finite differences otherwise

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

Robust loss

#### maxIter?

`number`

Maximum accepted iterations

#### model

(`x`, `params`) => `number`

Prediction for
  one datum `x[i]`

#### p0

`number`[]

Initial parameters

#### x

`any`[]

Independent data, one entry per observation (numbers,
  or arrays for several variables)

#### xTol?

`number`

Max relative step component on an accepted step

#### y

`number`[]

Dependent data, same length as x

## Returns

`object`

`fx` is the cost, 0.5 * sum of squared residuals (with a robust loss,
  the robust cost)

### converged

> **converged**: `boolean`

### cov

> **cov**: `number`[][]

### fx

> **fx**: `number`

### iterations

> **iterations**: `number`

### params

> **params**: `number`[]

### stdErr

> **stdErr**: `number`[]

## Example

```ts
const { params, stdErr } = curveFit({
  model: (t, [a, b, c]) => a * Math.exp(-b * t) + c,
  x: [0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4],
  y: [3.02, 1.80, 1.17, 0.85, 0.66, 0.59, 0.55, 0.52, 0.51],
  p0: [1, 1, 0],
});
// params ≈ [2.524, 1.322, 0.496], stdErr ≈ [0.0078, 0.0100, 0.0043]
```
