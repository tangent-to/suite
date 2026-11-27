---
title: "curveFit"
---

> **curveFit**(`spec?`): `any`

Defined in: [leastsq.js:341](https://github.com/tangent-to/opt/blob/ef719b00d73e8bbdb84b44ca84887d5158edf2e8/src/leastsq.js#L341)

Fit a scalar model to (x, y) data, scipy.optimize.curve_fit style.

## Parameters

### spec?

#### model

`Function`

(x, params) => number for a scalar datum x

#### options?

`any`

Remaining keys are passed to leastSquares
  (jacobian, maxIter, fTol, xTol, gTol, lambda0, lambdaUp, lambdaDown, history)

#### p0

`number`[]

Initial parameters

#### x

`number`[]

Independent data

#### y

`number`[]

Dependent data, same length as x

## Returns

`any`

{params, cov, stdErr, fx, iterations, converged}
