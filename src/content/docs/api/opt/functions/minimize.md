---
title: "minimize"
---

> **minimize**(`spec?`): `any`

Defined in: [minimize.js:63](https://github.com/tangent-to/opt/blob/ef719b00d73e8bbdb84b44ca84887d5158edf2e8/src/minimize.js#L63)

Minimize a scalar function of one or more variables.

## Parameters

### spec?

#### f

`Function`

Objective returning a number, {loss, gradient}, or {value, gradient}

#### grad?

`Function`

Gradient: (x) => Array<number> (gradient methods only)

#### method?

`string`

One of methods()

#### options?

`any`

Remaining keys are passed to the method
  (maxIter, tol, learningRate, fTol, xTol, history, verbose, ...)

#### x0

`number`[]

Initial parameters

## Returns

`any`

{x, fx, iterations, converged, method, ...}
