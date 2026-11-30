---
title: "default"
---

> **default**: `object`

Defined in: [index.js:53](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/index.js#L53)

## Type Declaration

### adam

> **adam**: (`f`, `x0`, `options?`) => `object`

Minimize a function with Adam (adaptive moment estimation).

#### Parameters

##### f

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective: a number, or with its gradient as `{loss, gradient}` or
  `{value, gradient}`

##### x0

`number`[]

Initial parameters

##### options?

###### beta1?

`number`

First-moment decay

###### beta2?

`number`

Second-moment decay

###### epsilon?

`number`

Added to the denominator

###### grad?

(`x`) => `number`[]

Gradient when `f` returns
  a number; central differences otherwise

###### h?

`number`

Finite-difference step, without a gradient

###### learningRate?

`number`

Step size

###### maxIter?

`number`

Maximum iterations

###### tol?

`number`

Convergence tolerance on the gradient norm

###### verbose?

`boolean`

Log progress every 100 iterations

#### Returns

`object`

##### converged

> **converged**: `boolean`

##### fx

> **fx**: `number`

##### history

> **history**: `object`

###### history.gradNorm

> **gradNorm**: `number`[]

###### history.loss

> **loss**: `number`[]

##### iterations

> **iterations**: `number`

##### nfev

> **nfev**: `number`

##### success

> **success**: `boolean`

##### x

> **x**: `number`[]

### AdamOptimizer

> **AdamOptimizer**: *typeof* [`AdamOptimizer`](../classes/AdamOptimizer.md)

### adamStep

> **adamStep**: (`x`, `gradient`, `state?`, `options?`) => `object`

Take one Adam step in place (Kingma and Ba, 2015): bias-corrected first and second moments.

Keep one state per parameter tensor. The step count lives in the state, so
bias correction is right however many tensors share one options object.

#### Parameters

##### x

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

moved in place

##### gradient

`ArrayLike`\<`number`\>

same length as x

##### state?

from
  the previous call; null to start

###### m

`Float64Array`

###### t

`number`

###### v

`Float64Array`

##### options?

read on every call

###### beta1?

`number`

First-moment decay

###### beta2?

`number`

Second-moment decay

###### epsilon?

`number`

Added to the denominator

###### learningRate?

`number`

Step size

#### Returns

`object`

the state, to
  pass to the next call

##### m

> **m**: `Float64Array`

##### t

> **t**: `number`

##### v

> **v**: `Float64Array`

#### Example

```ts
const x = [3, -2];
let state = null;
for (let i = 0; i < 500; i++) {
  state = adamStep(x, [2 * x[0], 2 * x[1]], state, { learningRate: 0.1 });
}
// x ≈ [0, 0]
```

### createOptimizer

> **createOptimizer**: (`name`, `options?`) => [`GradientDescent`](../classes/GradientDescent.md) \| [`MomentumOptimizer`](../classes/MomentumOptimizer.md) \| [`RMSProp`](../classes/RMSProp.md) \| [`AdamOptimizer`](../classes/AdamOptimizer.md)

Create a `tangent/ds`-style optimizer by name.

#### Parameters

##### name

`"gd"` \| `"gradient_descent"` \| `"sgd"` \| `"momentum"` \| `"rmsprop"` \| `"adam"`

Case-insensitive;
  `'gd'`, `'gradient_descent'` and `'sgd'` all give a `GradientDescent`

##### options?

`any` = `{}`

The class's constructor options

#### Returns

[`GradientDescent`](../classes/GradientDescent.md) \| [`MomentumOptimizer`](../classes/MomentumOptimizer.md) \| [`RMSProp`](../classes/RMSProp.md) \| [`AdamOptimizer`](../classes/AdamOptimizer.md)

#### Throws

for an unknown name

#### Example

```ts
const opt = createOptimizer('adam', { learningRate: 0.1 });
opt.minimize((x) => ({ loss: x[0] ** 2, gradient: [2 * x[0]] }), [3]).x; // ≈ [0]
```

### curveFit

> **curveFit**: (`spec`) => `object`

Fit a model to (x, y) data by least squares, scipy.optimize.curve_fit style.

The residuals are `y[i] - model(x[i], params)`; the keys after `p0` go to
`leastSquares`. `cov` is `inv(J^T J) * s^2` with `s^2 = 2 * fx / (m - n)`;
it and `stdErr` are NaN with a robust loss, with no more data than
parameters, or when `J^T J` is singular.

#### Parameters

##### spec?

###### bounds?

\[`number`, `number`\][]

Per-parameter
  [lo, hi] box bounds, null/±Infinity for an open side

###### fScale?

`number`

Residual scale for the robust losses

###### fTol?

`number`

Relative cost reduction on an accepted step

###### gTol?

`number`

Inf-norm of the gradient J^T r

###### jacobian?

(`p`) => `number`[][]

m-by-n Jacobian of
  the residuals, which is minus the model's; finite differences otherwise

###### lambda0?

`number`

Initial damping

###### lambdaDown?

`number`

Damping decrease factor on acceptance

###### lambdaUp?

`number`

Damping increase factor on rejection

###### loss?

`"linear"` \| `"huber"` \| `"soft_l1"` \| `"cauchy"`

Robust loss

###### maxIter?

`number`

Maximum accepted iterations

###### model

(`x`, `params`) => `number`

Prediction for
  one datum `x[i]`

###### p0

`number`[]

Initial parameters

###### x

`any`[]

Independent data, one entry per observation (numbers,
  or arrays for several variables)

###### xTol?

`number`

Max relative step component on an accepted step

###### y

`number`[]

Dependent data, same length as x

#### Returns

`object`

`fx` is the cost, 0.5 * sum of squared residuals (with a robust loss,
  the robust cost)

##### converged

> **converged**: `boolean`

##### cov

> **cov**: `number`[][]

##### fx

> **fx**: `number`

##### iterations

> **iterations**: `number`

##### params

> **params**: `number`[]

##### stdErr

> **stdErr**: `number`[]

#### Example

```ts
const { params, stdErr } = curveFit({
  model: (t, [a, b, c]) => a * Math.exp(-b * t) + c,
  x: [0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4],
  y: [3.02, 1.80, 1.17, 0.85, 0.66, 0.59, 0.55, 0.52, 0.51],
  p0: [1, 1, 0],
});
// params ≈ [2.524, 1.322, 0.496], stdErr ≈ [0.0078, 0.0100, 0.0043]
```

### gradientDescent

> **gradientDescent**: (`f`, `x0`, `options?`) => `object`

Minimize a function by plain gradient descent, with optional backtracking line search.

#### Parameters

##### f

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective: a number, or with its gradient as `{loss, gradient}` or
  `{value, gradient}`

##### x0

`number`[]

Initial parameters

##### options?

###### grad?

(`x`) => `number`[]

Gradient when `f` returns
  a number; central differences otherwise

###### h?

`number`

Finite-difference step, without a gradient

###### learningRate?

`number`

Step size

###### lineSearch?

`boolean`

Backtracking (Armijo) line search
  in place of the fixed learning rate

###### maxIter?

`number`

Maximum iterations

###### tol?

`number`

Convergence tolerance on the gradient norm

###### verbose?

`boolean`

Log progress every 100 iterations

#### Returns

`object`

`history.learningRate` holds the step size used at each iteration

##### converged

> **converged**: `boolean`

##### fx

> **fx**: `number`

##### history

> **history**: `object`

###### history.gradNorm

> **gradNorm**: `number`[]

###### history.learningRate

> **learningRate**: `number`[]

###### history.loss

> **loss**: `number`[]

##### iterations

> **iterations**: `number`

##### nfev

> **nfev**: `number`

##### success

> **success**: `boolean`

##### x

> **x**: `number`[]

### GradientDescent

> **GradientDescent**: *typeof* [`GradientDescent`](../classes/GradientDescent.md)

### gradientStep

> **gradientStep**: (`x`, `gradient`, `_state?`, `options?`) => `null`

Take one plain gradient-descent step in place: `x -= lr · g`.

Stateless; returns `null` so it has the signature of the other steps,
`state = step(x, gradient, state, options)`.

#### Parameters

##### x

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

moved in place

##### gradient

`ArrayLike`\<`number`\>

same length as x

##### \_state?

`null` = `null`

unused

##### options?

read on every call

###### learningRate?

`number`

Step size

#### Returns

`null`

### help

> **help**: (`name?`) => `Promise`\<`string`\>

This package's documentation, for where the README is out of reach, such
as a notebook, and for coding assistants.

#### Parameters

##### name?

`string`

an export, such as `'minimize'`

#### Returns

`Promise`\<`string`\>

its declaration, options and examples; without
  `name`, the overview and a line per export

#### Example

```ts
await help();           // overview and index
await help('minimize');  // one export in full
```

### lbfgs

> **lbfgs**: (`f`, `x0`, `options?`) => `object`

Minimize a function with L-BFGS.

#### Parameters

##### f

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective: a number, or with its gradient as `{loss, gradient}` or
  `{value, gradient}`

##### x0

`number`[]

Initial parameters

##### options?

###### c1?

`number`

Line search sufficient-decrease constant

###### c2?

`number`

Line search curvature constant

###### fTol?

`number`

Relative function-decrease tolerance

###### grad?

(`x`) => `number`[]

Gradient when `f` returns
  a number; central differences otherwise

###### h?

`number`

Finite-difference step, without a gradient

###### maxIter?

`number`

Maximum iterations

###### memory?

`number`

Number of curvature pairs kept

###### tol?

`number`

Convergence tolerance on the gradient norm

###### verbose?

`boolean`

Log progress every 10 iterations

#### Returns

`object`

`converged` is false if the line search fails; `fevals` is a deprecated
  alias of `nfev`; `success` equals `converged`

##### converged

> **converged**: `boolean`

##### fevals

> **fevals**: `number`

##### fx

> **fx**: `number`

##### history

> **history**: `object`

###### history.gradNorm

> **gradNorm**: `number`[]

###### history.loss

> **loss**: `number`[]

##### iterations

> **iterations**: `number`

##### nfev

> **nfev**: `number`

##### success

> **success**: `boolean`

##### x

> **x**: `number`[]

### leastSquares

> **leastSquares**: (`spec`) => `object`

Minimize a sum of squared residuals, 0.5 * sum(r(p)^2), with Levenberg-Marquardt.

#### Parameters

##### spec?

###### bounds?

\[`number`, `number`\][]

Per-parameter
  [lo, hi] box bounds (MINUIT transform; null/±Infinity for unbounded sides)

###### fScale?

`number`

Residual scale at which the robust losses
  start to flatten (scipy's f_scale)

###### fTol?

`number`

Relative cost reduction on an accepted step

###### gTol?

`number`

Inf-norm of the gradient J^T r

###### history?

`boolean`

Record {cost, lambda} per accepted iteration

###### jacobian?

(`p`) => `number`[][]

m-by-n Jacobian of
  the residuals; central finite differences otherwise

###### lambda0?

`number`

Initial damping

###### lambdaDown?

`number`

Damping decrease factor on acceptance

###### lambdaUp?

`number`

Damping increase factor on rejection

###### loss?

`"linear"` \| `"huber"` \| `"soft_l1"` \| `"cauchy"`

Robust
  losses down-weight outliers (IRLS, scipy least_squares semantics)

###### maxIter?

`number`

Maximum accepted iterations

###### residuals

(`p`) => `number`[]

Residual vector, length m

###### x0

`number`[]

Initial parameters of length n

###### xTol?

`number`

Max relative step component on an accepted step

#### Returns

`object`

`fx` is the cost, 0.5 * sum(r^2) (with a robust loss, 0.5 * fScale^2 *
  sum(rho)); `residuals` are at `x`; `bounded` is set with `bounds`

##### bounded?

> `optional` **bounded?**: `boolean`

##### converged

> **converged**: `boolean`

##### fevals

> **fevals**: `number`

##### fx

> **fx**: `number`

##### history?

> `optional` **history?**: `object`[]

##### iterations

> **iterations**: `number`

##### residuals

> **residuals**: `number`[]

##### x

> **x**: `number`[]

#### Example

```ts
const r = leastSquares({
  residuals: ([a, b]) => [10 * (b - a * a), 1 - a],
  x0: [-1.2, 1],
});
r.x;  // ≈ [1, 1]
r.fx; // ≈ 0
```

### methods

> **methods**: () => `string`[]

List the method names `minimize` accepts, aliases included.

#### Returns

`string`[]

`['neldermead', 'nelder-mead', 'lbfgs', 'l-bfgs', 'gd', 'sgd', 'gradient_descent', 'adam']`

### minimize

> **minimize**: (`spec`) => `object`

Minimize a scalar function of one or more variables.

The other keys of `spec` go to the method; each method's defaults are on
`nelderMead`, `lbfgs`, `gradientDescent` and `adam`.

#### Parameters

##### spec?

###### beta1?

`number`

Adam constant

###### beta2?

`number`

Adam constant

###### bounds?

\[`number`, `number`\][]

`[lo, hi]`
  per parameter, `null` or ±Infinity for an open side; works with every method

###### c1?

`number`

Line-search constant (L-BFGS)

###### c2?

`number`

Line-search constant (L-BFGS)

###### chi?

`number`

Nelder-Mead expansion coefficient

###### epsilon?

`number`

Adam constant

###### f

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective: a number, `{loss, gradient}` or `{value, gradient}` (what
  `@tangent.to/grad`'s `valueAndGrad` and `compile` return)

###### fTol?

`number`

Function tolerance (Nelder-Mead, L-BFGS)

###### grad?

(`x`) => `number`[]

Gradient, for the
  gradient methods when `f` returns a number; central differences otherwise

###### h?

`number`

Finite-difference step for the gradient

###### history?

`boolean`

Nelder-Mead: record the simplex per
  iteration (the other methods always return a history)

###### learningRate?

`number`

Step size (gd, adam)

###### lineSearch?

`boolean`

Backtracking line search (gd)

###### maxIter?

`number`

Iteration cap

###### memory?

`number`

Curvature pairs kept (L-BFGS)

###### method?

`"gd"` \| `"gradient_descent"` \| `"sgd"` \| `"adam"` \| `"neldermead"` \| `"nelder-mead"` \| `"lbfgs"` \| `"l-bfgs"`

Case-insensitive; `'lbfgs'` for smooth objectives

###### nonZeroDelta?

`number`

Nelder-Mead initial simplex scale

###### psi?

`number`

Nelder-Mead contraction coefficient

###### rho?

`number`

Nelder-Mead reflection coefficient

###### sigma?

`number`

Nelder-Mead shrink coefficient

###### tol?

`number`

Gradient-norm tolerance; for Nelder-Mead, the
  default of `fTol`

###### verbose?

`boolean`

Log progress (gradient methods)

###### x0

`number`[]

Initial parameters

###### xTol?

`number`

Simplex-size tolerance (Nelder-Mead)

###### zeroDelta?

`number`

Nelder-Mead initial simplex offset

#### Returns

`object`

`method` is the name as given, lowercased; `bounded` is set with
  `bounds`; `history` is the method's (with bounds, its points and
  gradient norms are in internal coordinates); `fevals` (Nelder-Mead,
  L-BFGS) is a deprecated alias of `nfev`

##### bounded?

> `optional` **bounded?**: `boolean`

##### converged

> **converged**: `boolean`

##### fevals?

> `optional` **fevals?**: `number`

##### fx

> **fx**: `number`

##### history?

> `optional` **history?**: `any`

##### iterations

> **iterations**: `number`

##### method

> **method**: `string`

##### nfev

> **nfev**: `number`

##### success

> **success**: `boolean`

##### x

> **x**: `number`[]

#### Example

```ts
const r = minimize({
  f: ([a, b]) => (1 - a) ** 2 + 100 * (b - a * a) ** 2,
  x0: [-1.2, 1],
  method: 'lbfgs',
});
r.x;         // ≈ [1, 1]
r.converged; // true
```

### minimizeScalar

> **minimizeScalar**: (`f`, `options?`) => `object`

Minimize a univariate function.

#### Parameters

##### f

(`x`) => `number`

Objective

##### options?

###### bracket?

`number`[]

[a, b] to auto-bracket
  from (downhill), or a full bracketing triple [a, b, c] with f(b) <= f(a), f(b) <= f(c)

###### maxIter?

`number`

Maximum iterations

###### method?

`"brent"` \| `"golden"`

Brent's method or
  golden-section search; case-insensitive

###### xTol?

`number`

Relative tolerance on x

#### Returns

`object`

`fevals` is a deprecated alias of `nfev`; `success` equals `converged`

##### converged

> **converged**: `boolean`

##### fevals

> **fevals**: `number`

##### fx

> **fx**: `number`

##### iterations

> **iterations**: `number`

##### nfev

> **nfev**: `number`

##### success

> **success**: `boolean`

##### x

> **x**: `number`

#### Throws

if no minimum can be bracketed (f monotonic or unbounded below)

#### Example

```ts
minimizeScalar(Math.cos, { bracket: [2, 4] }).x; // 3.14159265441603
```

### momentumDescent

> **momentumDescent**: (`f`, `x0`, `options?`) => `object`

Minimize a function by gradient descent with momentum.

#### Parameters

##### f

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective: a number, or with its gradient as `{loss, gradient}` or
  `{value, gradient}`

##### x0

`number`[]

Initial parameters

##### options?

###### grad?

(`x`) => `number`[]

Gradient when `f` returns
  a number; central differences otherwise

###### h?

`number`

Finite-difference step, without a gradient

###### learningRate?

`number`

Step size

###### maxIter?

`number`

Maximum iterations

###### momentum?

`number`

Momentum coefficient

###### tol?

`number`

Convergence tolerance on the gradient norm

###### verbose?

`boolean`

Log progress every 100 iterations

#### Returns

`object`

##### converged

> **converged**: `boolean`

##### fx

> **fx**: `number`

##### history

> **history**: `object`

###### history.gradNorm

> **gradNorm**: `number`[]

###### history.loss

> **loss**: `number`[]

##### iterations

> **iterations**: `number`

##### nfev

> **nfev**: `number`

##### success

> **success**: `boolean`

##### x

> **x**: `number`[]

### MomentumOptimizer

> **MomentumOptimizer**: *typeof* [`MomentumOptimizer`](../classes/MomentumOptimizer.md)

### momentumStep

> **momentumStep**: (`x`, `gradient`, `state?`, `options?`) => `object`

Take one gradient-descent-with-momentum step in place: `v = μ v + lr · g; x -= v`.

#### Parameters

##### x

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

moved in place

##### gradient

`ArrayLike`\<`number`\>

same length as x

##### state?

from the previous call;
  null to start

###### velocity

`Float64Array`

##### options?

read on every call

###### learningRate?

`number`

Step size

###### momentum?

`number`

μ

#### Returns

`object`

the state, to pass to the next call

##### velocity

> **velocity**: `Float64Array`

### nelderMead

> **nelderMead**: (`f`, `x0`, `options?`) => `object`

Minimize a function using the Nelder-Mead downhill simplex method.

Stops when the simplex's f spread is below `fTol` and its best two
vertices are within `xTol` in every coordinate.

#### Parameters

##### f

(`x`) => `number` \| \{ `loss`: `number`; \} \| \{ `value`: `number`; \}

Objective;
  a returned gradient is ignored

##### x0

`number`[]

Initial parameters

##### options?

###### chi?

`number`

Expansion coefficient

###### fTol?

`number`

Convergence tolerance on f spread across the simplex

###### history?

`boolean`

Record {x, fx, simplex} per iteration

###### maxIter?

`number`

Maximum iterations, n = x0.length

###### nonZeroDelta?

`number`

Relative perturbation for nonzero x0 entries

###### psi?

`number`

Contraction coefficient

###### rho?

`number`

Reflection coefficient

###### sigma?

`number`

Reduction (shrink) coefficient

###### tol?

`number`

Alias of `fTol`, read when `fTol` is not given

###### xTol?

`number`

Convergence tolerance on x spread across the simplex

###### zeroDelta?

`number`

Absolute perturbation for zero x0 entries

#### Returns

`object`

`fevals` is a deprecated alias of `nfev`; `success` equals `converged`

##### converged

> **converged**: `boolean`

##### fevals

> **fevals**: `number`

##### fx

> **fx**: `number`

##### history?

> `optional` **history?**: `object`[]

##### iterations

> **iterations**: `number`

##### nfev

> **nfev**: `number`

##### success

> **success**: `boolean`

##### x

> **x**: `number`[]

### numericalGradient

> **numericalGradient**: (`f`, `x`, `options?`) => `number`[]

Approximate the gradient of a scalar function by central finite differences.

#### Parameters

##### f

(`x`) => `number`

Scalar function

##### x

`number`[]

Point at which to evaluate the gradient

##### options?

###### h?

`number`

Absolute step size

#### Returns

`number`[]

Gradient approximation

#### Example

```ts
numericalGradient(([a, b]) => a * a + 3 * b, [1, 2]); // ≈ [2, 3]
```

### numericalHessian

> **numericalHessian**: (`f`, `x`, `options?`) => `number`[][]

Approximate the Hessian of a scalar function by central finite differences.

Per-component step h_j = step * max(1, |x_j|).

#### Parameters

##### f

(`x`) => `number`

Scalar function

##### x

`number`[]

Point of length n

##### options?

###### step?

`number`

Relative step size

#### Returns

`number`[][]

n-by-n symmetric Hessian

### numericalJacobian

> **numericalJacobian**: (`f`, `x`, `options?`) => `number`[][]

Approximate the Jacobian of a vector-valued function by central finite differences.

Per-component step h_j = step * max(1, |x_j|).

#### Parameters

##### f

(`x`) => `ArrayLike`\<`number`\>

Function returning m values

##### x

`number`[]

Point of length n

##### options?

###### step?

`number`

Relative step size

#### Returns

`number`[][]

m-by-n Jacobian, `J[i][j] = d f_i / d x_j`

### rmsprop

> **rmsprop**: (`f`, `x0`, `options?`) => `object`

Minimize a function with RMSProp.

#### Parameters

##### f

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective: a number, or with its gradient as `{loss, gradient}` or
  `{value, gradient}`

##### x0

`number`[]

Initial parameters

##### options?

###### decay?

`number`

Decay of the running mean of squared gradients

###### epsilon?

`number`

Added to the denominator

###### grad?

(`x`) => `number`[]

Gradient when `f` returns
  a number; central differences otherwise

###### h?

`number`

Finite-difference step, without a gradient

###### learningRate?

`number`

Step size

###### maxIter?

`number`

Maximum iterations

###### tol?

`number`

Convergence tolerance on the gradient norm

###### verbose?

`boolean`

Log progress every 100 iterations

#### Returns

`object`

##### converged

> **converged**: `boolean`

##### fx

> **fx**: `number`

##### history

> **history**: `object`

###### history.gradNorm

> **gradNorm**: `number`[]

###### history.loss

> **loss**: `number`[]

##### iterations

> **iterations**: `number`

##### nfev

> **nfev**: `number`

##### success

> **success**: `boolean`

##### x

> **x**: `number`[]

### RMSProp

> **RMSProp**: *typeof* [`RMSProp`](../classes/RMSProp.md)

### rmspropStep

> **rmspropStep**: (`x`, `gradient`, `state?`, `options?`) => `object`

Take one RMSProp step in place: a running mean of squared gradients scales each coordinate's step.

#### Parameters

##### x

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

moved in place

##### gradient

`ArrayLike`\<`number`\>

same length as x

##### state?

from the previous call;
  null to start

###### cache

`Float64Array`

##### options?

read on every call

###### decay?

`number`

Decay of the running mean

###### epsilon?

`number`

Added to the denominator

###### learningRate?

`number`

Step size

#### Returns

`object`

the state, to pass to the next call

##### cache

> **cache**: `Float64Array`

### rootScalar

> **rootScalar**: (`f`, `options`) => `object`

Find a root of a univariate function inside a sign-changing bracket.

#### Parameters

##### f

(`x`) => `number`

Function

##### options?

###### bracket

`number`[]

[a, b] with f(a) and f(b) of opposite
  signs (required)

###### maxIter?

`number`

Maximum iterations

###### method?

`"brent"` \| `"bisect"`

Brent-Dekker or
  bisection; case-insensitive

###### rTol?

`number`

Relative tolerance on x

###### xTol?

`number`

Absolute tolerance on x

#### Returns

`object`

`fevals` is a deprecated alias of `nfev`; `success` equals `converged`

##### converged

> **converged**: `boolean`

##### fevals

> **fevals**: `number`

##### fx

> **fx**: `number`

##### iterations

> **iterations**: `number`

##### nfev

> **nfev**: `number`

##### success

> **success**: `boolean`

##### x

> **x**: `number`

#### Throws

if f(a) and f(b) have the same sign, or f is not finite

#### Example

```ts
rootScalar(Math.cos, { bracket: [1, 2] }).x; // 1.5707963267948966
```

### solve

> **solve**: (`A`, `b`) => `number`[]

Solve the linear system A x = b by Gaussian elimination with scaled partial pivoting.

#### Parameters

##### A

`number`[][]

n-by-n coefficient matrix (not mutated)

##### b

`number`[]

Right-hand side of length n (not mutated)

#### Returns

`number`[]

Solution vector x

#### Throws

If A is not square, b has the wrong length, or A is singular

### version

> **version**: `string`

This package's version.
