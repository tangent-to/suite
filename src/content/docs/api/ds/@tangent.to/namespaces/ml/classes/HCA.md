---
title: "HCA"
---

Defined in: [ml/estimators/HCA.js:19](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L19)

Agglomerative hierarchical clustering on Euclidean distances.

Fit on numeric rows, `fit(X)`, or on a table (an array of row objects, or an
Arquero table), `fit({ data, columns })`. After `fit`: `model` (`{ dendrogram,
linkage, n }`, each merge `{ cluster1, cluster2, distance, size }`; pass it to
`plot.plotHCA`), and `labels` when `k` is set. Time grows as n³.

## Extends

- `Estimator`

## Constructors

### Constructor

> **new HCA**(`params?`): `HCA`

Defined in: [ml/estimators/HCA.js:26](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L26)

#### Parameters

##### params?

###### k?

`number`

Cut into `k` clusters after fitting, setting `labels`

###### linkage?

`"single"` \| `"average"` \| `"complete"` \| `"ward"`

###### omit_missing?

`boolean`

Table fits: drop rows missing a value in `columns`

#### Returns

`HCA`

#### Overrides

`Estimator.constructor`

## Properties

### \_state

> **\_state**: `object`

Defined in: [core/estimators/estimator.js:39](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L39)

#### Inherited from

`Estimator._state`

***

### \_warnings

> **\_warnings**: `any`[]

Defined in: [core/estimators/estimator.js:41](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L41)

#### Inherited from

`Estimator._warnings`

***

### fitted

> **fitted**: `boolean`

Defined in: [core/estimators/estimator.js:37](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L37)

#### Inherited from

`Estimator.fitted`

***

### labels

> **labels**: `number`[]

Defined in: [ml/estimators/HCA.js:31](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L31)

***

### model

> **model**: `any`

Defined in: [ml/estimators/HCA.js:30](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L30)

***

### params

> **params**: `object`

Defined in: [ml/estimators/HCA.js:29](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L29)

#### k

> **k**: `any` = `null`

#### linkage

> **linkage**: `string` = `'average'`

#### omit\_missing

> **omit\_missing**: `boolean` = `true`

#### Inherited from

`Estimator.params`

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

`Estimator._prepareArgsForFit`

***

### \_repr\_html\_()

> **\_repr\_html\_**(): `string`

Defined in: [core/estimators/estimator.js:213](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L213)

Observable/Jupyter HTML representation

#### Returns

`string`

HTML representation

#### Inherited from

`Estimator._repr_html_`

***

### clearWarnings()

> **clearWarnings**(): `void`

Defined in: [core/estimators/estimator.js:151](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L151)

Clear all warnings

#### Returns

`void`

#### Inherited from

`Estimator.clearWarnings`

***

### cut()

> **cut**(`k`): `number`[]

Defined in: [ml/estimators/HCA.js:95](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L95)

Flat clusters: the dendrogram cut into `k` clusters.

#### Parameters

##### k

`number`

Number of clusters, 1 to n

#### Returns

`number`[]

Cluster label per row

***

### cutHeight()

> **cutHeight**(`height`): `number`[]

Defined in: [ml/estimators/HCA.js:105](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L105)

Flat clusters: the merges up to distance `height`.

#### Parameters

##### height

`number`

Merge distance threshold

#### Returns

`number`[]

Cluster label per row

***

### fit()

> **fit**(`X`, `opts?`): `HCA`

Defined in: [ml/estimators/HCA.js:43](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L43)

Fit the hierarchical clustering model.

#### Parameters

##### X

`any`

Feature matrix (n observations × p features), or a declarative options object ({ data, columns/X, ... }).

##### opts?

Optional fitting overrides.

###### k?

`number`

Optional number of clusters to cut the dendrogram into after fitting.

###### linkage?

`"single"` \| `"average"` \| `"complete"` \| `"ward"`

Linkage method.

###### omit_missing?

`boolean`

Whether to drop rows with missing values.

#### Returns

`HCA`

The fitted estimator (for chaining).

#### Overrides

`Estimator.fit`

***

### getMemoryUsage()

> **getMemoryUsage**(): `string`

Defined in: [core/estimators/estimator.js:109](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L109)

Get memory usage in human-readable format

#### Returns

`string`

Memory usage string (e.g., "2.3 MB" or "145 KB")

#### Inherited from

`Estimator.getMemoryUsage`

***

### getParams()

> **getParams**(): `any`

Defined in: [core/estimators/estimator.js:306](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L306)

Get a shallow copy of parameters.

#### Returns

`any`

#### Inherited from

`Estimator.getParams`

***

### getState()

> **getState**(): `any`

Defined in: [core/estimators/estimator.js:77](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L77)

Get comprehensive model state

#### Returns

`any`

State information including fitted status, memory estimate, warnings

#### Inherited from

`Estimator.getState`

***

### getWarnings()

> **getWarnings**(): `any`[]

Defined in: [core/estimators/estimator.js:136](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L136)

Get all warnings

#### Returns

`any`[]

Array of warning objects

#### Inherited from

`Estimator.getWarnings`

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

`Estimator.getWarningsByType`

***

### hasWarnings()

> **hasWarnings**(): `boolean`

Defined in: [core/estimators/estimator.js:144](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L144)

Check if model has warnings

#### Returns

`boolean`

#### Inherited from

`Estimator.hasWarnings`

***

### isFitted()

> **isFitted**(): `boolean`

Defined in: [core/estimators/estimator.js:48](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L48)

Check if model is fitted

#### Returns

`boolean`

#### Inherited from

`Estimator.isFitted`

***

### predict()

> **predict**(): `void`

Defined in: [core/estimators/estimator.js:470](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L470)

Predict should be implemented by supervised estimators.

#### Returns

`void`

#### Inherited from

`Estimator.predict`

***

### save()

> **save**(): `string`

Defined in: [core/estimators/estimator.js:375](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L375)

Save model to JSON string

#### Returns

`string`

JSON representation of the model

#### Inherited from

`Estimator.save`

***

### setParams()

> **setParams**(`params?`): `HCA`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`HCA`

#### Inherited from

`Estimator.setParams`

***

### summary()

> **summary**(): `any`

Defined in: [ml/estimators/HCA.js:114](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L114)

The fit in one object: `{ linkage, n, merges, maxDistance }`, and `k`, `nClusters` when `k` is set.

#### Returns

`any`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [ml/estimators/HCA.js:141](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L141)

The fitted model as a plain object; `HCA.fromJSON` restores it.

#### Returns

`any`

#### Overrides

`Estimator.toJSON`

***

### transform()

> **transform**(): `void`

Defined in: [core/estimators/estimator.js:477](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L477)

Transform should be implemented by transformers.

#### Returns

`void`

#### Inherited from

`Estimator.transform`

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

`Estimator._fromParams`

***

### fromJSON()

> `static` **fromJSON**(`obj?`): `HCA`

Defined in: [ml/estimators/HCA.js:151](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HCA.js#L151)

An estimator from `toJSON()`'s object: built with its parameters, then
given the saved fields. (An object from an older version, with `state`
instead of `fields`, restores the parameters and that state only.)

#### Parameters

##### obj?

#### Returns

`HCA`

#### Overrides

`Estimator.fromJSON`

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

`Estimator.load`
