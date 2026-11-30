---
title: "minimize"
---

> **minimize**(`spec?`): `object`

Defined in: [minimize.js:105](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/minimize.js#L105)

Minimize a scalar function of one or more variables.

The other keys of `spec` go to the method; each method's defaults are on
`nelderMead`, `lbfgs`, `gradientDescent` and `adam`.

## Parameters

### spec?

#### beta1?

`number`

Adam constant

#### beta2?

`number`

Adam constant

#### bounds?

\[`number`, `number`\][]

`[lo, hi]`
  per parameter, `null` or ±Infinity for an open side; works with every method

#### c1?

`number`

Line-search constant (L-BFGS)

#### c2?

`number`

Line-search constant (L-BFGS)

#### chi?

`number`

Nelder-Mead expansion coefficient

#### epsilon?

`number`

Adam constant

#### f

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective: a number, `{loss, gradient}` or `{value, gradient}` (what
  `@tangent.to/grad`'s `valueAndGrad` and `compile` return)

#### fTol?

`number`

Function tolerance (Nelder-Mead, L-BFGS)

#### grad?

(`x`) => `number`[]

Gradient, for the
  gradient methods when `f` returns a number; central differences otherwise

#### h?

`number`

Finite-difference step for the gradient

#### history?

`boolean`

Nelder-Mead: record the simplex per
  iteration (the other methods always return a history)

#### learningRate?

`number`

Step size (gd, adam)

#### lineSearch?

`boolean`

Backtracking line search (gd)

#### maxIter?

`number`

Iteration cap

#### memory?

`number`

Curvature pairs kept (L-BFGS)

#### method?

`"gd"` \| `"gradient_descent"` \| `"sgd"` \| `"adam"` \| `"neldermead"` \| `"nelder-mead"` \| `"lbfgs"` \| `"l-bfgs"`

Case-insensitive; `'lbfgs'` for smooth objectives

#### nonZeroDelta?

`number`

Nelder-Mead initial simplex scale

#### psi?

`number`

Nelder-Mead contraction coefficient

#### rho?

`number`

Nelder-Mead reflection coefficient

#### sigma?

`number`

Nelder-Mead shrink coefficient

#### tol?

`number`

Gradient-norm tolerance; for Nelder-Mead, the
  default of `fTol`

#### verbose?

`boolean`

Log progress (gradient methods)

#### x0

`number`[]

Initial parameters

#### xTol?

`number`

Simplex-size tolerance (Nelder-Mead)

#### zeroDelta?

`number`

Nelder-Mead initial simplex offset

## Returns

`object`

`method` is the name as given, lowercased; `bounded` is set with
  `bounds`; `history` is the method's (with bounds, its points and
  gradient norms are in internal coordinates); `fevals` (Nelder-Mead,
  L-BFGS) is a deprecated alias of `nfev`

### bounded?

> `optional` **bounded?**: `boolean`

### converged

> **converged**: `boolean`

### fevals?

> `optional` **fevals?**: `number`

### fx

> **fx**: `number`

### history?

> `optional` **history?**: `any`

### iterations

> **iterations**: `number`

### method

> **method**: `string`

### nfev

> **nfev**: `number`

### success

> **success**: `boolean`

### x

> **x**: `number`[]

## Example

```ts
const r = minimize({
  f: ([a, b]) => (1 - a) ** 2 + 100 * (b - a * a) ** 2,
  x0: [-1.2, 1],
  method: 'lbfgs',
});
r.x;         // ≈ [1, 1]
r.converged; // true
```
