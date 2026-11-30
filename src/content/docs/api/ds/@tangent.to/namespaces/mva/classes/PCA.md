---
title: "PCA"
---

Defined in: [mva/estimators/PCA.js:52](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L52)

Principal component analysis by SVD (eigenvalues on n - 1; `scale`
divides by the population SD).

Fit a table with `fit({ data, columns })` (an array of row objects or an
Arquero table; rows with a missing value are dropped) or a numeric matrix.
After `fit`, `pca.model` holds `eigenvalues`, `varianceExplained`
(proportions), `scores` (`{ pc1, pc2, ... }` per row), `loadings`
(`{ variable, pc1, ... }` per variable), `means`, `sds`, `components`
(unit eigenvectors) and `featureNames`; pass it to `plot.ordiplot`.

## Example

```ts
const pca = new mva.PCA({ scale: true }).fit({ data: rows, columns: ['a', 'b', 'c'] });
pca.model.varianceExplained;  // [0.839, 0.161, 0.0002]
pca.model.scores[0];          // { pc1: -0.447, pc2: 0.641, pc3: 0.026 }
pca.transform({ data: newRows, columns: ['a', 'b', 'c'] }); // [{ pc1, pc2, pc3 }, ...]
```

## Extends

- `Transformer`

## Constructors

### Constructor

> **new PCA**(`params?`): `PCA`

Defined in: [mva/estimators/PCA.js:62](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L62)

#### Parameters

##### params?

###### center?

`boolean`

Center the columns

###### columns?

`string`[]

Columns to use, or names for a numeric matrix's columns

###### omit_missing?

`boolean`

Drop rows with a missing value

###### scale?

`boolean`

Scale the columns to unit variance (PCA on correlations)

###### scaling?

`1` \| `2`

Biplot scaling as vegan's: 2 scales the loadings by sqrt(eigenvalue)
  (correlation biplot), 1 the scores (distance biplot)

#### Returns

`PCA`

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

Defined in: [mva/estimators/PCA.js:66](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L66)

***

### params

> **params**: `object`

Defined in: [mva/estimators/PCA.js:65](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L65)

#### center

> **center**: `boolean` = `true`

#### columns

> **columns**: `any` = `null`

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

### clearWarnings()

> **clearWarnings**(): `void`

Defined in: [core/estimators/estimator.js:151](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L151)

Clear all warnings

#### Returns

`void`

#### Inherited from

`Transformer.clearWarnings`

***

### cumulativeVariance()

> **cumulativeVariance**(): `number`[]

Defined in: [mva/estimators/PCA.js:150](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L150)

Cumulative proportion of variance explained, per component.

#### Returns

`number`[]

***

### fit()

> **fit**(`X`, `opts?`): `PCA`

Defined in: [mva/estimators/PCA.js:78](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L78)

Fit PCA: `fit({ data, columns })` on a table, or `fit(X, opts)` on a numeric
matrix. The constructor's options can also be given here.

#### Parameters

##### X

`number`[][] \| \{ `center?`: `boolean`; `columns?`: `string`[]; `data`: `any`; `omit_missing?`: `boolean`; `scale?`: `boolean`; `scaling?`: `1` \| `2`; \}

Data matrix (n samples × p features), or `{ data, columns }`

##### opts?

With a matrix; `columns` names its columns (else `var1`..`varN` in the loadings)

###### center?

`boolean`

###### columns?

`string`[]

###### omit_missing?

`boolean`

###### scale?

`boolean`

###### scaling?

`1` \| `2`

#### Returns

`PCA`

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

Defined in: [mva/estimators/PCA.js:184](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L184)

Retrieve site or variable scores with optional scaling.

#### Parameters

##### type?

`"sites"` \| `"samples"` \| `"variables"` \| `"loadings"`

##### scaled?

`boolean` = `true`

return scaled or raw coordinates

#### Returns

`any`[]

`{ pc1, ... }` per row, or `{ variable, pc1, ... }` per variable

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

> **setParams**(`params?`): `PCA`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`PCA`

#### Inherited from

`Transformer.setParams`

***

### summary()

> **summary**(): `any`

Defined in: [mva/estimators/PCA.js:160](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L160)

The fit in brief.

#### Returns

`any`

`{ nComponents, eigenvalues, varianceExplained, cumulativeVariance, centered, scaled,
  scaling, means, sds }`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [mva/estimators/PCA.js:205](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L205)

The fitted estimator as a plain object; `PCA.fromJSON` restores it.

#### Returns

`any`

#### Overrides

`Transformer.toJSON`

***

### transform()

> **transform**(`X`): `any`[]

Defined in: [mva/estimators/PCA.js:123](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L123)

Scores of new data on the fitted components.

#### Parameters

##### X

`any`

Data matrix, or `{ data, columns }` (columns default to the fitted ones)

#### Returns

`any`[]

Score objects, one per row, keyed by component (e.g. `pc1`, `pc2`, ...)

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

> `static` **fromJSON**(`obj?`): `PCA`

Defined in: [mva/estimators/PCA.js:219](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/PCA.js#L219)

Restore PCA instance from JSON produced by toJSON().

#### Parameters

##### obj?

`any` = `{}`

#### Returns

`PCA`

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
