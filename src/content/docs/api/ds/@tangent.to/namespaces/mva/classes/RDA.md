---
title: "RDA"
---

Defined in: [mva/estimators/RDA.js:69](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L69)

Redundancy analysis: PCA of the responses' fitted values on the predictors,
as vegan's `rda(Y ~ X)`, with its permutation test (`anova.cca`).

Fit a table with `fit({ data, response: ['sp1', 'sp2'], predictors: ['pH',
'temp'] })` (rows with a missing value dropped) or matrices with
`fit(Y, X)`. After `fit`, `rda.model` holds `scores` (`{ rda1, ... }` per
row), `loadings` (responses, `{ variable, rda1, ... }`), `constraintScores`
(predictors), `eigenvalues`, `varianceExplained` (share of the constrained
variance per axis), `constrainedVariance` (proportion of the total
explained by the predictors) and `coefficients`; pass it to `plot.ordiplot`.

## Extends

- `Transformer`

## Constructors

### Constructor

> **new RDA**(`params?`): `RDA`

Defined in: [mva/estimators/RDA.js:77](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L77)

#### Parameters

##### params?

###### constrained?

`boolean`

Ordinate the fitted values (RDA); `false` the residuals

###### omit_missing?

`boolean`

Drop rows with a missing value (table fits)

###### scale?

`boolean`

Standardize the responses

###### scaling?

`1` \| `2`

Biplot scaling, as `PCA`'s

#### Returns

`RDA`

#### Overrides

`Transformer.constructor`

## Properties

### \_state

> **\_state**: `object`

Defined in: [core/estimators/estimator.js:39](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L39)

#### Inherited from

`Transformer._state`

***

### \_warnings

> **\_warnings**: `any`[]

Defined in: [core/estimators/estimator.js:41](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L41)

#### Inherited from

`Transformer._warnings`

***

### fitted

> **fitted**: `boolean`

Defined in: [core/estimators/estimator.js:37](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L37)

#### Inherited from

`Transformer.fitted`

***

### model

> **model**: `any`

Defined in: [mva/estimators/RDA.js:81](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L81)

***

### params

> **params**: `object`

Defined in: [mva/estimators/RDA.js:80](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L80)

#### constrained

> **constrained**: `boolean` = `true`

#### omit\_missing

> **omit\_missing**: `boolean` = `true`

#### scale

> **scale**: `boolean` = `false`

#### scaling

> **scaling**: `number` = `2`

#### Inherited from

`Transformer.params`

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

`Transformer._prepareArgsForFit`

***

### \_repr\_html\_()

> **\_repr\_html\_**(): `string`

Defined in: [core/estimators/estimator.js:213](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L213)

Observable/Jupyter HTML representation

#### Returns

`string`

HTML representation

#### Inherited from

`Transformer._repr_html_`

***

### anova()

> **anova**(`options?`): `any`

Defined in: [mva/estimators/RDA.js:239](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L239)

Alias for [RDA#permutationTest](#permutationtest) mirroring R's `anova(rda_model)`.

#### Parameters

##### options?

###### permutations?

`number`

###### seed?

`number`

#### Returns

`any`

***

### clearWarnings()

> **clearWarnings**(): `void`

Defined in: [core/estimators/estimator.js:151](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L151)

Clear all warnings

#### Returns

`void`

#### Inherited from

`Transformer.clearWarnings`

***

### fit()

> **fit**(`Y`, `X?`, `opts?`): `RDA`

Defined in: [mva/estimators/RDA.js:93](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L93)

Fit RDA: `fit({ data, response, predictors })` on a table, or `fit(Y, X, opts)` on matrices.

#### Parameters

##### Y

`number`[][] \| \{ `constrained?`: `boolean`; `data`: `any`; `omit_missing?`: `boolean`; `predictors`: `string` \| `string`[]; `response`: `string` \| `string`[]; `scale?`: `boolean`; `scaling?`: `1` \| `2`; \}

Response matrix
  (n samples × q responses), or `{ data, response, predictors }`

##### X?

`number`[][] = `null`

Predictor matrix (n samples × p predictors), with a response matrix

##### opts?

The constructor's options, with matrices

###### constrained?

`boolean`

###### scale?

`boolean`

###### scaling?

`1` \| `2`

#### Returns

`RDA`

The fitted estimator (for chaining)

#### Overrides

`Transformer.fit`

***

### fitTransform()

> **fitTransform**(...`args`): `void`

Defined in: [core/estimators/estimator.js:740](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L740)

Convenience: fit then transform
Returns transformed data.

#### Parameters

##### args

...`any`[]

#### Returns

`void`

#### Inherited from

`Transformer.fitTransform`

***

### getMemoryUsage()

> **getMemoryUsage**(): `string`

Defined in: [core/estimators/estimator.js:109](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L109)

Get memory usage in human-readable format

#### Returns

`string`

Memory usage string (e.g., "2.3 MB" or "145 KB")

#### Inherited from

`Transformer.getMemoryUsage`

***

### getParams()

> **getParams**(): `any`

Defined in: [core/estimators/estimator.js:306](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L306)

Get a shallow copy of parameters.

#### Returns

`any`

#### Inherited from

`Transformer.getParams`

***

### getScores()

> **getScores**(`type?`, `scaled?`): `any`[]

Defined in: [mva/estimators/RDA.js:249](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L249)

Retrieve site (scores), response loadings, or predictor constraint scores.

#### Parameters

##### type?

`"sites"` \| `"samples"` \| `"variables"` \| `"loadings"` \| `"responses"` \| `"constraints"` \| `"predictors"`

##### scaled?

`boolean` = `true`

#### Returns

`any`[]

***

### getState()

> **getState**(): `any`

Defined in: [core/estimators/estimator.js:77](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L77)

Get comprehensive model state

#### Returns

`any`

State information including fitted status, memory estimate, warnings

#### Inherited from

`Transformer.getState`

***

### getWarnings()

> **getWarnings**(): `any`[]

Defined in: [core/estimators/estimator.js:136](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L136)

Get all warnings

#### Returns

`any`[]

Array of warning objects

#### Inherited from

`Transformer.getWarnings`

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

`Transformer.getWarningsByType`

***

### hasWarnings()

> **hasWarnings**(): `boolean`

Defined in: [core/estimators/estimator.js:144](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L144)

Check if model has warnings

#### Returns

`boolean`

#### Inherited from

`Transformer.hasWarnings`

***

### isFitted()

> **isFitted**(): `boolean`

Defined in: [core/estimators/estimator.js:48](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L48)

Check if model is fitted

#### Returns

`boolean`

#### Inherited from

`Transformer.isFitted`

***

### permutationTest()

> **permutationTest**(`options?`): `any`

Defined in: [mva/estimators/RDA.js:228](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L228)

Global permutation test of the constrained ordination (vegan `anova.cca`).

#### Parameters

##### options?

###### permutations?

`number`

###### seed?

`number`

#### Returns

`any`

`{ pseudoF, pValue, permutations, dfModel, dfResidual, constrainedInertia,
  residualInertia, totalInertia, constrainedProportion, eigenvalues }`

***

### predict()

> **predict**(): `void`

Defined in: [core/estimators/estimator.js:470](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L470)

Predict should be implemented by supervised estimators.

#### Returns

`void`

#### Inherited from

`Transformer.predict`

***

### save()

> **save**(): `string`

Defined in: [core/estimators/estimator.js:375](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L375)

Save model to JSON string

#### Returns

`string`

JSON representation of the model

#### Inherited from

`Transformer.save`

***

### setParams()

> **setParams**(`params?`): `RDA`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`RDA`

#### Inherited from

`Transformer.setParams`

***

### summary()

> **summary**(): `any`

Defined in: [mva/estimators/RDA.js:194](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L194)

The fit in brief.

#### Returns

`any`

`{ constrainedVariance, eigenvalues, varianceExplained, samples, predictors, responses,
  scaling, constrained }`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [mva/estimators/RDA.js:288](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L288)

The fitted estimator as a plain object; `RDA.fromJSON` restores it.

#### Returns

`any`

#### Overrides

`Transformer.toJSON`

***

### transform()

> **transform**(`Y`, `X?`, `opts?`): `any`[]

Defined in: [mva/estimators/RDA.js:163](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L163)

Site scores of new data: `transform({ data, response, predictors })` or `transform(Y, X)`.

#### Parameters

##### Y

`any`

Response matrix, or `{ data, response, predictors }`

##### X?

`number`[][]

Predictor matrix, with a response matrix

##### opts?

Transform options

###### omit_missing?

`boolean`

Whether to drop rows with missing values (declarative inputs)

#### Returns

`any`[]

Canonical score objects, one per row (keyed `rda1`, `rda2`, ...)

#### Overrides

`Transformer.transform`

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

`Transformer._fromParams`

***

### fromJSON()

> `static` **fromJSON**(`obj?`): `RDA`

Defined in: [mva/estimators/RDA.js:302](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/RDA.js#L302)

Restore an instance from JSON produced by toJSON().

#### Parameters

##### obj?

`any` = `{}`

#### Returns

`RDA`

#### Overrides

`Transformer.fromJSON`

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

`Transformer.load`
