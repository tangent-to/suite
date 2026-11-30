---
title: "default"
---

> **default**: `object`

Defined in: [index.js:58](https://github.com/tangent-to/ode/blob/f55f6f2aca1f6abc1806494acf059327d1603d02/src/index.js#L58)

Convenience bundle of every solver under one object, so consumers can
`import ode from '@tangent.to/ode'` and call `ode.solve(...)`, `ode.rk45(...)`, etc.

## Type Declaration

### euler

> **euler**: (`f`, `tSpan`, `y0`, `options`) => `object`

Integrate y' = f(t, y) with the forward Euler method (1st order).

#### Parameters

##### f

`Function`

(t, y) => dydt; y is Array<number>, returns Array<number> (or scalar)

##### tSpan

\[`number`, `number`\]

[t0, tEnd] (tEnd may be < t0 for backward integration)

##### y0

`number` \| `number`[]

Initial state

##### options

###### nSteps?

`number`

Number of equal steps across tSpan

###### step?

`number`

Fixed step size h > 0 (required unless nSteps given; wins if both)

#### Returns

`object`

Solver result

##### message

> **message**: `string`

##### nfev

> **nfev**: `number`

##### nsteps

> **nsteps**: `number`

##### success

> **success**: `boolean`

##### t

> **t**: `number`[]

##### y

> **y**: `number`[] \| `number`[][]

### rk2

> **rk2**: (`f`, `tSpan`, `y0`, `options`) => `object`

Integrate y' = f(t, y) with the explicit midpoint method (2nd order).

#### Parameters

##### f

`Function`

(t, y) => dydt; y is Array<number>, returns Array<number> (or scalar)

##### tSpan

\[`number`, `number`\]

[t0, tEnd] (tEnd may be < t0 for backward integration)

##### y0

`number` \| `number`[]

Initial state

##### options

###### nSteps?

`number`

Number of equal steps across tSpan

###### step?

`number`

Fixed step size h > 0 (required unless nSteps given; wins if both)

#### Returns

`object`

Solver result

##### message

> **message**: `string`

##### nfev

> **nfev**: `number`

##### nsteps

> **nsteps**: `number`

##### success

> **success**: `boolean`

##### t

> **t**: `number`[]

##### y

> **y**: `number`[] \| `number`[][]

### rk4

> **rk4**: (`f`, `tSpan`, `y0`, `options`) => `object`

Integrate y' = f(t, y) with the classic 4th-order Runge-Kutta method.

#### Parameters

##### f

`Function`

(t, y) => dydt; y is Array<number>, returns Array<number> (or scalar)

##### tSpan

\[`number`, `number`\]

[t0, tEnd] (tEnd may be < t0 for backward integration)

##### y0

`number` \| `number`[]

Initial state

##### options

###### nSteps?

`number`

Number of equal steps across tSpan

###### step?

`number`

Fixed step size h > 0 (required unless nSteps given; wins if both)

#### Returns

`object`

Solver result

##### message

> **message**: `string`

##### nfev

> **nfev**: `number`

##### nsteps

> **nsteps**: `number`

##### success

> **success**: `boolean`

##### t

> **t**: `number`[]

##### y

> **y**: `number`[] \| `number`[][]

### rk45

> **rk45**: (`f`, `tSpan`, `y0`, `options?`) => `object`

Integrate y' = f(t, y) with adaptive Dormand-Prince RK45.

#### Parameters

##### f

`Function`

(t, y) => dydt; y is Array<number>, returns Array<number> (or scalar)

##### tSpan

\[`number`, `number`\]

[t0, tEnd] (tEnd may be < t0 for backward integration)

##### y0

`number` \| `number`[]

Initial state

##### options?

###### atol?

`number`

Absolute tolerance

###### events?

`Function` \| `Function`[]

g(t, y) => number; a root marks an event

###### firstStep?

`number`

Initial step size (auto if omitted)

###### maxStep?

`number`

Maximum step size

###### maxSteps?

`number`

Safety cap on accepted+rejected steps

###### rtol?

`number`

Relative tolerance

###### tEval?

`number`[]

Times at which to report the solution (dense output)

#### Returns

`object`

Solver result

##### events?

> `optional` **events?**: `object`[]

##### message

> **message**: `string`

##### nfev

> **nfev**: `number`

##### nsteps

> **nsteps**: `number`

##### success

> **success**: `boolean`

##### t

> **t**: `number`[]

##### y

> **y**: `number`[] \| `number`[][]

### rosenbrock

> **rosenbrock**: (`f`, `tSpan`, `y0`, `options?`) => `object`

Integrate the stiff system y' = f(t, y) with an adaptive 4(3)
Rosenbrock-Wanner method (Kaps-Rentrop with Shampine's coefficients).

#### Parameters

##### f

`Function`

(t, y) => dydt; y is Array<number>, returns Array<number> (or scalar)

##### tSpan

\[`number`, `number`\]

[t0, tEnd] (tEnd may be < t0 for backward integration)

##### y0

`number` \| `number`[]

Initial state

##### options?

###### atol?

`number`

Absolute tolerance

###### firstStep?

`number`

Initial step size (auto if omitted)

###### jac?

`Function`

(t, y) => nested n x n Jacobian df/dy; central finite
  differences are used when omitted

###### maxStep?

`number`

Maximum step size

###### maxSteps?

`number`

Safety cap on accepted+rejected steps

###### rtol?

`number`

Relative tolerance

###### tEval?

`number`[]

Times at which to report the solution; dense output
  uses cubic Hermite interpolation between accepted steps

#### Returns

`object`

Solver result

##### message

> **message**: `string`

##### nfev

> **nfev**: `number`

##### njev

> **njev**: `number`

##### nsteps

> **nsteps**: `number`

##### success

> **success**: `boolean`

##### t

> **t**: `number`[]

##### y

> **y**: `number`[] \| `number`[][]

### solve

> **solve**: (`f`, `tSpan`, `y0`, `options?`) => `object`

Solve an initial value problem, dispatching by method name (scipy
solve_ivp style). Defaults to adaptive RK45.

#### Parameters

##### f

`Function`

(t, y) => dydt

##### tSpan

\[`number`, `number`\]

[t0, tEnd]

##### y0

`number` \| `number`[]

Initial state

##### options?

the method, and that solver's own options

###### atol?

`number`

rk45 and rosenbrock: absolute tolerance

###### events?

`Function` \| `Function`[]

rk45: g(t, y) => number; a root marks an event

###### firstStep?

`number`

rk45 and rosenbrock: initial step size

###### jac?

`Function`

rosenbrock: (t, y) => Jacobian, when it is known

###### maxStep?

`number`

rk45 and rosenbrock: maximum step size

###### maxSteps?

`number`

rk45 and rosenbrock: cap on accepted and rejected steps

###### method?

`string`

'rk45' | 'rosenbrock' | 'euler' | 'rk2' | 'rk4'

###### nSteps?

`number`

euler, rk2 and rk4: number of equal steps

###### rtol?

`number`

rk45 and rosenbrock: relative tolerance

###### step?

`number`

euler, rk2 and rk4: fixed step size

###### tEval?

`number`[]

rk45 and rosenbrock: times to report (dense output)

#### Returns

`object`

Solver result (fields depend on the chosen method)

##### events?

> `optional` **events?**: `object`[]

##### message

> **message**: `string`

##### nfev

> **nfev**: `number`

##### njev?

> `optional` **njev?**: `number`

##### nsteps

> **nsteps**: `number`

##### success

> **success**: `boolean`

##### t

> **t**: `number`[]

##### y

> **y**: `number`[] \| `number`[][]
