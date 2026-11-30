---
title: "GaussianProcessRegressor"
---

Defined in: [ml/estimators/GaussianProcessRegressor.js:280](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L280)

Gaussian process regression, scikit-learn style: posterior mean, standard
deviation, covariance and samples, with the kernel's hyperparameters
optionally fitted by maximum marginal likelihood.

Kernels: `RBF`, `Matern`, `RationalQuadratic`, `Periodic`, `DotProduct`,
`ConstantKernel`, `WhiteKernel` (noise to estimate), summed with
`SumKernel`. `alpha` is known noise, never tuned.

## Example

```ts
const gp = new ml.GaussianProcessRegressor({ kernel: 'rbf', optimize: true });
gp.fit([[0], [1], [2], [3]], [0, 0.8, 0.9, 0.1]);
gp.predict([[1.5]], { returnStd: true }); // { mean: [1.007], std: [0.033] }
gp.kernel.getParams();                    // { lengthScale: 1.195, variance: 0.394 }
```

## Extends

- `Regressor`

## Constructors

### Constructor

> **new GaussianProcessRegressor**(`opts?`): `GaussianProcessRegressor`

Defined in: [ml/estimators/GaussianProcessRegressor.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L297)

#### Parameters

##### opts?

###### alpha?

`number` \| `number`[]

Known noise variance on the diagonal of K, a scalar or one
  per observation (alias `noiseLevel`); a scalar is also `'rational_quadratic'`'s alpha

###### kernel?

[`Kernel`](Kernel.md) \| `"rbf"` \| `"matern"` \| `"periodic"` \| `"rational_quadratic"` \| `"constant"`

A kernel, or a
  name built with the options below

###### lengthScale?

`number`

Named kernel: length scale

###### normalizeY?

`boolean`

Standardize y for the fit; outputs on y's scale (alias `normalize_y`)

###### nRestarts?

`number`

Random restarts of the optimizer (alias `nRestartsOptimizer`)

###### nu?

`number`

`'matern'`: 0.5, 1.5, 2.5 or Infinity

###### optimize?

`boolean`

Fit the kernel's hyperparameters (also `optimizer` set to anything
  but false/null)

###### period?

`number`

`'periodic'`: period

###### randomState?

`number`

Seed of the restarts (alias `seed`)

###### variance?

`number`

Named kernel: signal variance (alias `amplitude`)

#### Returns

`GaussianProcessRegressor`

#### Overrides

`Regressor.constructor`

## Properties

### \_alphaDiag

> **\_alphaDiag**: `number`[]

Defined in: [ml/estimators/GaussianProcessRegressor.js:369](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L369)

***

### \_alphaVector

> **\_alphaVector**: `number`[] \| `number`[][]

Defined in: [ml/estimators/GaussianProcessRegressor.js:366](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L366)

***

### \_L

> **\_L**: [`Matrix`](../../core/namespaces/linalg/classes/Matrix.md)

Defined in: [ml/estimators/GaussianProcessRegressor.js:365](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L365)

***

### \_predictAD

> **\_predictAD**: `object`

Defined in: [ml/estimators/GaussianProcessRegressor.js:465](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L465)

#### meanFn

> **meanFn**: `any`

#### stdFn

> **stdFn**: `any`

***

### \_seed

> **\_seed**: `any`

Defined in: [ml/estimators/GaussianProcessRegressor.js:360](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L360)

***

### \_state

> **\_state**: `object`

Defined in: [core/estimators/estimator.js:39](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L39)

#### Inherited from

`Regressor._state`

***

### \_warnings

> **\_warnings**: `any`[]

Defined in: [core/estimators/estimator.js:41](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L41)

#### Inherited from

`Regressor._warnings`

***

### \_XTrain

> **\_XTrain**: [`Matrix`](../../core/namespaces/linalg/classes/Matrix.md)

Defined in: [ml/estimators/GaussianProcessRegressor.js:363](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L363)

***

### \_yMean

> **\_yMean**: `number`

Defined in: [ml/estimators/GaussianProcessRegressor.js:348](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L348)

***

### \_yStd

> **\_yStd**: `number`

Defined in: [ml/estimators/GaussianProcessRegressor.js:349](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L349)

***

### \_yTrain

> **\_yTrain**: `any`[] \| `number`[]

Defined in: [ml/estimators/GaussianProcessRegressor.js:364](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L364)

***

### alpha

> **alpha**: `any`

Defined in: [ml/estimators/GaussianProcessRegressor.js:340](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L340)

***

### fitted

> **fitted**: `boolean`

Defined in: [core/estimators/estimator.js:37](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L37)

#### Inherited from

`Regressor.fitted`

***

### kernel

> **kernel**: [`Kernel`](Kernel.md) \| [`RBF`](RBF.md) \| [`Periodic`](Periodic.md) \| [`RationalQuadratic`](RationalQuadratic.md) \| [`Matern`](Matern.md)

Defined in: [ml/estimators/GaussianProcessRegressor.js:302](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L302)

***

### logMarginalLikelihood\_

> **logMarginalLikelihood\_**: `number`

Defined in: [ml/estimators/GaussianProcessRegressor.js:370](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L370)

***

### normalizeY

> **normalizeY**: `any`

Defined in: [ml/estimators/GaussianProcessRegressor.js:347](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L347)

***

### nRestarts

> **nRestarts**: `any`

Defined in: [ml/estimators/GaussianProcessRegressor.js:359](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L359)

***

### optimize

> **optimize**: `boolean`

Defined in: [ml/estimators/GaussianProcessRegressor.js:356](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L356)

***

### params

> **params**: `any`

Defined in: [core/estimators/estimator.js:36](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L36)

#### Inherited from

`Regressor.params`

## Methods

### \_computePosteriorCovariance()

> **\_computePosteriorCovariance**(`XTest`, `KStar`): `object`

Defined in: [ml/estimators/GaussianProcessRegressor.js:986](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L986)

#### Parameters

##### XTest

`any`

##### KStar

`any`

#### Returns

`object`

##### covarianceMatrix

> **covarianceMatrix**: `any`

##### diag

> **diag**: `any`[]

***

### \_prepareArgsForFit()

> **\_prepareArgsForFit**(`args?`): \{ `columns?`: `undefined`; `columnsX`: `any`[]; `prepared`: `boolean`; `raw?`: `undefined`; `rows`: `any`[]; `X`: `any`[][]; `y`: `any`[]; \} \| \{ `columns`: `any`[]; `columnsX?`: `undefined`; `prepared`: `boolean`; `raw?`: `undefined`; `rows`: `any`[]; `X`: `any`[][]; `y?`: `undefined`; \} \| \{ `columns?`: `undefined`; `columnsX?`: `undefined`; `prepared?`: `undefined`; `raw`: `any`[]; `rows?`: `undefined`; `X?`: `undefined`; `y?`: `undefined`; \}

Defined in: [core/estimators/estimator.js:413](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L413)

Convenience helper: parse arguments passed to fit/predict/transform.

Supports declarative table-style inputs:
 - fit({ X, y, data, omit_missing })
 - fit({ data, columns, ... })

Returns an object { X, y, prepared, rows } where X/y are numeric arrays
if preparation was required, otherwise returns the original values.

Note: this helper only prepares numeric matrices/vectors using core table utilities;
it does not perform encoding of categorical predictors.

#### Parameters

##### args?

`any`[] = `[]`

#### Returns

\{ `columns?`: `undefined`; `columnsX`: `any`[]; `prepared`: `boolean`; `raw?`: `undefined`; `rows`: `any`[]; `X`: `any`[][]; `y`: `any`[]; \} \| \{ `columns`: `any`[]; `columnsX?`: `undefined`; `prepared`: `boolean`; `raw?`: `undefined`; `rows`: `any`[]; `X`: `any`[][]; `y?`: `undefined`; \} \| \{ `columns?`: `undefined`; `columnsX?`: `undefined`; `prepared?`: `undefined`; `raw`: `any`[]; `rows?`: `undefined`; `X?`: `undefined`; `y?`: `undefined`; \}

#### Inherited from

`Regressor._prepareArgsForFit`

***

### \_r2()

> **\_r2**(`yTrue`, `yPred`): `number`

Defined in: [core/estimators/estimator.js:535](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L535)

#### Parameters

##### yTrue

`any`

##### yPred

`any`

#### Returns

`number`

#### Inherited from

`Regressor._r2`

***

### \_repr\_html\_()

> **\_repr\_html\_**(): `string`

Defined in: [core/estimators/estimator.js:213](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L213)

Observable/Jupyter HTML representation

#### Returns

`string`

HTML representation

#### Inherited from

`Regressor._repr_html_`

***

### clearWarnings()

> **clearWarnings**(): `void`

Defined in: [core/estimators/estimator.js:151](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L151)

Clear all warnings

#### Returns

`void`

#### Inherited from

`Regressor.clearWarnings`

***

### fit()

> **fit**(`X`, `y?`, `opts?`): `GaussianProcessRegressor`

Defined in: [ml/estimators/GaussianProcessRegressor.js:381](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L381)

Fit to `X` (n × d) and `y`, or to a table `{ X: columns, y: column, data }`.

#### Parameters

##### X

`any`

##### y?

`number`[] = `null`

##### opts?

###### alpha?

`number` \| `number`[]

Known noise variance, replacing the constructor's

#### Returns

`GaussianProcessRegressor`

#### Overrides

`Regressor.fit`

***

### getMemoryUsage()

> **getMemoryUsage**(): `string`

Defined in: [core/estimators/estimator.js:109](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L109)

Get memory usage in human-readable format

#### Returns

`string`

Memory usage string (e.g., "2.3 MB" or "145 KB")

#### Inherited from

`Regressor.getMemoryUsage`

***

### getParams()

> **getParams**(): `any`

Defined in: [core/estimators/estimator.js:306](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L306)

Get a shallow copy of parameters.

#### Returns

`any`

#### Inherited from

`Regressor.getParams`

***

### getState()

> **getState**(): `any`

Defined in: [core/estimators/estimator.js:77](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L77)

Get comprehensive model state

#### Returns

`any`

State information including fitted status, memory estimate, warnings

#### Inherited from

`Regressor.getState`

***

### getWarnings()

> **getWarnings**(): `any`[]

Defined in: [core/estimators/estimator.js:136](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L136)

Get all warnings

#### Returns

`any`[]

Array of warning objects

#### Inherited from

`Regressor.getWarnings`

***

### getWarningsByType()

> **getWarningsByType**(`type`): `any`[]

Defined in: [core/estimators/estimator.js:160](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L160)

Get warnings of a specific type

#### Parameters

##### type

`string`

Warning type

#### Returns

`any`[]

Filtered warnings

#### Inherited from

`Regressor.getWarningsByType`

***

### hasWarnings()

> **hasWarnings**(): `boolean`

Defined in: [core/estimators/estimator.js:144](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L144)

Check if model has warnings

#### Returns

`boolean`

#### Inherited from

`Regressor.hasWarnings`

***

### isFitted()

> **isFitted**(): `boolean`

Defined in: [core/estimators/estimator.js:48](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L48)

Check if model is fitted

#### Returns

`boolean`

#### Inherited from

`Regressor.isFitted`

***

### logMarginalLikelihood()

> **logMarginalLikelihood**(): `number`

Defined in: [ml/estimators/GaussianProcessRegressor.js:481](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L481)

Log marginal likelihood of the training data at the current
hyperparameters (after `fit`), `log p(y | X)`.

#### Returns

`number`

***

### predict()

> **predict**(`X`, `opts?`): `number`[] \| \{ `covariance?`: `number`[][]; `mean`: `number`[]; `std?`: `number`[]; \}

Defined in: [ml/estimators/GaussianProcessRegressor.js:811](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L811)

Posterior mean at `X` (m × d), with standard deviations or covariance on request.

#### Parameters

##### X

`number`[][]

##### opts?

###### returnCov?

`boolean`

The m × m posterior covariance

###### returnStd?

`boolean`

#### Returns

`number`[] \| \{ `covariance?`: `number`[][]; `mean`: `number`[]; `std?`: `number`[]; \}

The means, or `{ mean, std, covariance }` when either option is set

#### Overrides

`Regressor.predict`

***

### predictGradient()

> **predictGradient**(`x`): `object`

Defined in: [ml/estimators/GaussianProcessRegressor.js:861](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L861)

Predictive mean and standard deviation at one input, with their gradients
with respect to that input (for gradient-based search over inputs).
Stationary kernels only: RBF, Matern, WhiteKernel, ConstantKernel and sums.

#### Parameters

##### x

`number`[]

one input, length d

#### Returns

`object`

##### mean

> **mean**: `number`

##### meanGradient

> **meanGradient**: `number`[]

##### std

> **std**: `number`

##### stdGradient

> **stdGradient**: `number`[]

***

### sample()

> **sample**(`X`, `nSamples?`, `seed?`): `number`[][]

Defined in: [ml/estimators/GaussianProcessRegressor.js:898](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L898)

Draws from the posterior at `X`.

#### Parameters

##### X

`number`[][]

##### nSamples?

`number` = `1`

##### seed?

`number` = `null`

Seed; `Math.random` without one

#### Returns

`number`[][]

`nSamples` arrays, one value per row of `X`

***

### samplePrior()

> **samplePrior**(`X`, `nSamples?`, `seed?`): `number`[][]

Defined in: [ml/estimators/GaussianProcessRegressor.js:935](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L935)

Draws from the prior (the kernel alone, no fit needed) at `X`.

#### Parameters

##### X

`number`[][]

##### nSamples?

`number` = `1`

##### seed?

`number` = `null`

#### Returns

`number`[][]

`nSamples` arrays, one value per row of `X`

***

### save()

> **save**(): `string`

Defined in: [core/estimators/estimator.js:375](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L375)

Save model to JSON string

#### Returns

`string`

JSON representation of the model

#### Inherited from

`Regressor.save`

***

### score()

> **score**(`yTrueOrOpts`, `yPred`, `_opts?`, ...`args?`): `number`

Defined in: [core/estimators/estimator.js:507](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L507)

Default R^2 scoring implementation:
  1 - SS_res / SS_tot

Accepts either:
 - arrays: score(yTrue, yPred)
 - table-style: score({ X, y, data }) where predict will be called internally

#### Parameters

##### yTrueOrOpts

`any`

##### yPred

`any`

##### \_opts?

##### args?

...`any`[] = `{}`

#### Returns

`number`

#### Inherited from

`Regressor.score`

***

### setParams()

> **setParams**(`params?`): `GaussianProcessRegressor`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`GaussianProcessRegressor`

#### Inherited from

`Regressor.setParams`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [ml/estimators/GaussianProcessRegressor.js:1050](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L1050)

Serialize the kernel, settings and fitted state.

#### Returns

`any`

#### Overrides

`Regressor.toJSON`

***

### transform()

> **transform**(): `void`

Defined in: [core/estimators/estimator.js:477](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L477)

Transform should be implemented by transformers.

#### Returns

`void`

#### Inherited from

`Regressor.transform`

***

### \_fromParams()

> `protected` `static` **\_fromParams**(`params`): `Estimator`

Defined in: [core/estimators/estimator.js:367](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L367)

A new instance from saved parameters, for `fromJSON`; classes whose
constructor takes other arguments override it.

#### Parameters

##### params

`any`

#### Returns

`Estimator`

#### Inherited from

`Regressor._fromParams`

***

### fromJSON()

> `static` **fromJSON**(`json`): `GaussianProcessRegressor`

Defined in: [ml/estimators/GaussianProcessRegressor.js:1081](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GaussianProcessRegressor.js#L1081)

Rebuild a regressor from `toJSON()` output, with any of ds's kernels
(sums included); a custom `Kernel` subclass cannot be rebuilt.

#### Parameters

##### json

`any`

#### Returns

`GaussianProcessRegressor`

#### Overrides

`Regressor.fromJSON`

***

### load()

> `static` **load**(`jsonString`): `Estimator`

Defined in: [core/estimators/estimator.js:392](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L392)

Load model from JSON string

#### Parameters

##### jsonString

`string`

JSON representation

#### Returns

`Estimator`

Reconstructed estimator instance

#### Inherited from

`Regressor.load`
