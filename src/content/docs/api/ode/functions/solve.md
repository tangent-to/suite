---
title: "solve"
---

> **solve**(`f`, `tSpan`, `y0`, `options?`): `object`

Defined in: [index.js:43](https://github.com/tangent-to/ode/blob/f55f6f2aca1f6abc1806494acf059327d1603d02/src/index.js#L43)

Solve an initial value problem, dispatching by method name (scipy
solve_ivp style). Defaults to adaptive RK45.

## Parameters

### f

`Function`

(t, y) => dydt

### tSpan

\[`number`, `number`\]

[t0, tEnd]

### y0

`number` \| `number`[]

Initial state

### options?

the method, and that solver's own options

#### atol?

`number`

rk45 and rosenbrock: absolute tolerance

#### events?

`Function` \| `Function`[]

rk45: g(t, y) => number; a root marks an event

#### firstStep?

`number`

rk45 and rosenbrock: initial step size

#### jac?

`Function`

rosenbrock: (t, y) => Jacobian, when it is known

#### maxStep?

`number`

rk45 and rosenbrock: maximum step size

#### maxSteps?

`number`

rk45 and rosenbrock: cap on accepted and rejected steps

#### method?

`string`

'rk45' | 'rosenbrock' | 'euler' | 'rk2' | 'rk4'

#### nSteps?

`number`

euler, rk2 and rk4: number of equal steps

#### rtol?

`number`

rk45 and rosenbrock: relative tolerance

#### step?

`number`

euler, rk2 and rk4: fixed step size

#### tEval?

`number`[]

rk45 and rosenbrock: times to report (dense output)

## Returns

`object`

Solver result (fields depend on the chosen method)

### events?

> `optional` **events?**: `object`[]

### message

> **message**: `string`

### nfev

> **nfev**: `number`

### njev?

> `optional` **njev?**: `number`

### nsteps

> **nsteps**: `number`

### success

> **success**: `boolean`

### t

> **t**: `number`[]

### y

> **y**: `number`[] \| `number`[][]
