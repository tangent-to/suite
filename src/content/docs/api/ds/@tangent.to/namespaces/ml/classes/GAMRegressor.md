---
title: "GAMRegressor"
---

Defined in: [ml/estimators/GAM.js:318](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L318)

Generalized additive regression model (Gaussian, identity link), fitted as
mgcv's `gam(y ~ s(x1, bs = "cr", k) + ...)`: same bases, coefficients,
smoothing parameters (GCV or REML), edf, Bayesian covariance Vp and
smooth-term p-values (Wood 2013).

Each feature is a smooth `s(x)` unless listed in `linear`. Data: `fit(X, y)`
with numeric arrays, or `fit({ data, X: ['x1', 'x2'], y: 'y' })` with a
table (array of row objects or Arquero table; incomplete rows dropped).
Without `smoothMethod` or `lambda` the smooths are unpenalized.

## Example

```ts
const gam = new ml.GAMRegressor({ nSplines: 10, smoothMethod: 'REML', linear: ['z'] });
gam.fit({ data: rows, X: ['x', 'z'], y: 'y' });
gam.summary().smoothTerms;  // [{ term: 's(x)', edf: 8.62, refDf: 8.96, F: 232.3, pValue: 0, sp: 0.519, ... }]
gam.predict({ data: rows }); // one number per row
```

## Extends

- `Regressor`

## Constructors

### Constructor

> **new GAMRegressor**(`opts?`): `GAMRegressor`

Defined in: [ml/estimators/GAM.js:335](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L335)

#### Parameters

##### opts?

###### basis?

`"cr"` \| `"ps"` \| `"bs"` \| (`"cr"` \| `"ps"` \| `"bs"`)[]

mgcv's `bs`: cubic regression spline,
  P-spline or B-spline; `'tp'` throws (ds has no thin-plate spline)

###### knotPlacement?

`"quantile"` \| `"uniform"`

'cr' knots (mgcv: quantiles)

###### lambda?

`number` \| `number`[]

Fixed smoothing parameters on mgcv's `sp` scale,
  one value or one per smooth; overrides `smoothMethod`

###### linear?

(`string` \| `number`)[]

Features entered as linear terms, by index or column name,
  as `y ~ z + s(x)`

###### maxIter?

`number`

Maximum P-IRLS / Newton iterations

###### nSplines?

`number` \| `number`[]

Basis dimension of each smooth, mgcv's `k` (a smooth
  then has k - 1 coefficients); one value or one per feature

###### penaltyOrder?

`number`

'ps': difference order; 'bs': derivative order; 'cr': 2 only

###### smoothMethod?

`"GCV"` \| `"REML"`

Smoothing parameters by GCV (UBRE for the binomial,
  mgcv's "GCV.Cp") or REML; null: unpenalized smooths (mgcv's `fx = TRUE`) unless `lambda` is set

#### Returns

`GAMRegressor`

#### Overrides

`Regressor.constructor`

## Properties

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

### fitted

> **fitted**: `boolean`

Defined in: [core/estimators/estimator.js:37](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L37)

#### Inherited from

`Regressor.fitted`

***

### gam

> **gam**: `GAMBase`

Defined in: [ml/estimators/GAM.js:337](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L337)

***

### params

> **params**: `any`

Defined in: [core/estimators/estimator.js:36](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L36)

#### Inherited from

`Regressor.params`

## Methods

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

> **fit**(`X`, `y?`): `GAMRegressor`

Defined in: [ml/estimators/GAM.js:348](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L348)

Fit, as mgcv's `gam(y ~ s(x1) + ..., family = gaussian)`.

#### Parameters

##### X

`number`[][] \| \{ `data`: `any`[] \| \{ `objects`: () => `any`[]; \}; `X`: `string`[]; `y`: `string`; \}

Feature
  matrix, or a table with feature and response column names (`columns` is an alias of `X`)

##### y?

`number`[] = `null`

Response, with a matrix

#### Returns

`GAMRegressor`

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

### predict()

> **predict**(`X`): `number`[]

Defined in: [ml/estimators/GAM.js:373](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L373)

Predicted mean for each row.

#### Parameters

##### X

`number`[][] \| \{ `data`: `any`[] \| \{ `objects`: () => `any`[]; \}; `X?`: `string`[]; \}

Feature matrix,
  or `{ data }` (the fit's columns; incomplete rows dropped)

#### Returns

`number`[]

#### Overrides

`Regressor.predict`

***

### predictWithInterval()

> **predictWithInterval**(`X`, `level?`): `object`[]

Defined in: [ml/estimators/GAM.js:387](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L387)

Predictions with standard errors from the Bayesian covariance Vp (as
mgcv's `predict.gam(se.fit = TRUE)`) and normal confidence bands.

#### Parameters

##### X

`number`[][] \| \{ `data`: `any`[] \| \{ `objects`: () => `any`[]; \}; `X?`: `string`[]; \}

As `predict`

##### level?

`number` = `0.95`

Confidence level

#### Returns

`object`[]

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

> **setParams**(`params?`): `GAMRegressor`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`GAMRegressor`

#### Inherited from

`Regressor.setParams`

***

### summary()

> **summary**(): `any`

Defined in: [ml/estimators/GAM.js:413](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L413)

Summary as mgcv's summary.gam, as an object: parametric coefficients
with t tests, smooth terms with edf, Ref.df, F and p-value, R-sq.(adj),
deviance explained and the scale estimate.

#### Returns

`any`

`{ parametricTerms: [{ term, estimate, se, tValue, pValue }], smoothTerms: [{ term, edf,
  refDf, F, pValue, sp, nBasis, basis }], sp, criterion, scale, residualStdError, rSquared, adjRSquared,
  devExplained, edf, residualDf, n }`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [core/estimators/estimator.js:320](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L320)

The estimator, fitted or not, as a plain object for `JSON.stringify`;
the class's `fromJSON` restores it, predicting as before. Every field is
saved (nested estimators, trees and encoders included), as are numbers
JSON cannot hold (NaN, ±Infinity). A parameter that is a function (a
custom metric or criterion) cannot be saved and throws; `random`, used
only when fitting, is left out. Subclasses with their own format override
this and `fromJSON`.

#### Returns

`any`

#### Inherited from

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

> `static` **fromJSON**(`obj?`): `Estimator`

Defined in: [core/estimators/estimator.js:347](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L347)

An estimator from `toJSON()`'s object: built with its parameters, then
given the saved fields. (An object from an older version, with `state`
instead of `fields`, restores the parameters and that state only.)

#### Parameters

##### obj?

`any` = `{}`

#### Returns

`Estimator`

#### Inherited from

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
