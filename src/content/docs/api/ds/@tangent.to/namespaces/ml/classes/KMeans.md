---
title: "KMeans"
---

Defined in: [ml/estimators/KMeans.js:34](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L34)

K-means clustering (Lloyd's algorithm, k-means++ start, Euclidean distance).

Fit on numeric rows, `fit(X)`, or on a table (an array of row objects, or an
Arquero table), `fit({ data, columns })`. After `fit`: `labels` (cluster per
row, 0 to k - 1), `centroids`, `inertia` (within-cluster sum of squares),
`iterations`, `converged` (all also in `model`).

## Example

```ts
const rows = [{ x: 1, y: 1.1 }, { x: 1.2, y: 0.9 }, { x: 1, y: 1.1 },
  { x: 5, y: 5.1 }, { x: 5.1, y: 4.9 }, { x: 5, y: 5.1 }];
const km = new ml.KMeans({ k: 2, seed: 1 });
km.fit({ data: rows, columns: ['x', 'y'] });
km.labels;                    // [0, 0, 0, 1, 1, 1]
km.centroids;                 // [[1.07, 1.03], [5.03, 5.03]]
km.predict([[1, 1], [5, 5]]); // [0, 1]
```

## Extends

- `Estimator`

## Constructors

### Constructor

> **new KMeans**(`params?`): `KMeans`

Defined in: [ml/estimators/KMeans.js:42](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L42)

#### Parameters

##### params?

###### k?

`number` = `3`

Number of clusters

###### maxIter?

`number` = `300`

Maximum iterations

###### seed?

`number` = `null`

Seed of the k-means++ start; `null` uses `Math.random`

###### tol?

`number` = `1e-4`

Stop when the inertia changes by less than this

#### Returns

`KMeans`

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

### centroids

> **centroids**: `any`

Defined in: [ml/estimators/KMeans.js:97](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L97)

***

### converged

> **converged**: `any`

Defined in: [ml/estimators/KMeans.js:100](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L100)

***

### fitted

> **fitted**: `boolean`

Defined in: [ml/estimators/KMeans.js:51](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L51)

#### Inherited from

`Estimator.fitted`

***

### inertia

> **inertia**: `any`

Defined in: [ml/estimators/KMeans.js:98](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L98)

***

### iterations

> **iterations**: `any`

Defined in: [ml/estimators/KMeans.js:99](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L99)

***

### k

> **k**: `number`

Defined in: [ml/estimators/KMeans.js:44](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L44)

***

### labels

> **labels**: `any`

Defined in: [ml/estimators/KMeans.js:96](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L96)

***

### maxIter

> **maxIter**: `number`

Defined in: [ml/estimators/KMeans.js:45](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L45)

***

### model

> **model**: `any`

Defined in: [ml/estimators/KMeans.js:50](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L50)

***

### params

> **params**: `any`

Defined in: [core/estimators/estimator.js:36](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L36)

#### Inherited from

`Estimator.params`

***

### seed

> **seed**: `number`

Defined in: [ml/estimators/KMeans.js:47](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L47)

***

### tol

> **tol**: `number`

Defined in: [ml/estimators/KMeans.js:46](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L46)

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

### fit()

> **fit**(`X`, `opts?`): `KMeans`

Defined in: [ml/estimators/KMeans.js:61](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L61)

Fit the model: `fit(X)` on numeric rows, or `fit({ data, columns })` on a table
(rows missing a value in `columns` are dropped). One run from one k-means++ start.

#### Parameters

##### X

`any`

Numeric rows, or `{ data, columns }` (may also override `k`, ...)

##### opts?

Overrides, with numeric rows

###### k?

`number`

###### maxIter?

`number`

###### seed?

`number`

###### tol?

`number`

#### Returns

`KMeans`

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

> **predict**(`X`): `number`[]

Defined in: [ml/estimators/KMeans.js:111](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L111)

Nearest centroid of each new row.

#### Parameters

##### X

`any`

Numeric rows, or `{ data, columns }`

#### Returns

`number`[]

Cluster labels

#### Overrides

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

> **setParams**(`params?`): `KMeans`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`KMeans`

#### Inherited from

`Estimator.setParams`

***

### silhouetteScore()

> **silhouetteScore**(`X`, `labels?`): `number`

Defined in: [ml/estimators/KMeans.js:134](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L134)

Mean silhouette width of a clustering of `X`, by default the fitted labels.

#### Parameters

##### X

`any`

Numeric rows, or `{ data, columns }`

##### labels?

`number`[] = `null`

Cluster labels; defaults to `labels`

#### Returns

`number`

Between -1 and 1; higher is better separated

***

### summary()

> **summary**(): `object`

Defined in: [ml/estimators/KMeans.js:157](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L157)

The fit in one object.

#### Returns

`object`

##### centroids

> **centroids**: `number`[][]

##### converged

> **converged**: `boolean`

##### inertia

> **inertia**: `number`

##### iterations

> **iterations**: `number`

##### k

> **k**: `number`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [ml/estimators/KMeans.js:172](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L172)

The fitted model as a plain object; `KMeans.fromJSON` restores it.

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

> `static` **fromJSON**(`obj?`): `KMeans`

Defined in: [ml/estimators/KMeans.js:181](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/KMeans.js#L181)

An estimator from `toJSON()`'s object: built with its parameters, then
given the saved fields. (An object from an older version, with `state`
instead of `fields`, restores the parameters and that state only.)

#### Parameters

##### obj?

#### Returns

`KMeans`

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
