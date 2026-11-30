---
title: "HDBSCAN"
---

Defined in: [ml/estimators/HDBSCAN.js:31](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L31)

Hierarchical density-based clustering, matching scikit-learn's
`sklearn.cluster.HDBSCAN` (1.3): same labels, same membership
probabilities, same single-linkage and condensed trees.

Points are linked by mutual reachability distance (the larger of the two
core distances and the distance itself); clusters are the most stable
branches of the resulting hierarchy. Noise is labelled -1. Memory and time
grow as n².

```js
const model = new HDBSCAN({ minClusterSize: 10 });
model.fit({ data: penguins, columns: ['bill_length_mm', 'flipper_length_mm'] });
model.labels;        // cluster per row, -1 for noise
model.probabilities; // strength of each row's membership, in [0, 1]
```

After `fit`: `labels`, `probabilities`, `nClusters`, `nNoise`,
`coreDistances`, `singleLinkageTree` (rows `{ left, right, distance, size }`,
scipy linkage order), `condensedTree` (rows `{ parent, child, lambdaVal,
childSize }`), `stabilities` (`{ clusterId, node, stability }` per cluster).
The `plot.plotHDBSCAN*` helpers take the fitted estimator.

## Extends

- `Estimator`

## Constructors

### Constructor

> **new HDBSCAN**(`params?`): `HDBSCAN`

Defined in: [ml/estimators/HDBSCAN.js:44](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L44)

#### Parameters

##### params?

###### allowSingleCluster?

`boolean`

Whether all points may form one cluster.

###### alpha?

`number`

Distances are divided by alpha in the mutual reachability.

###### clusterSelectionEpsilon?

`number`

Clusters split below this distance are merged.

###### clusterSelectionMethod?

`"eom"` \| `"leaf"`

Excess of mass, or the leaves.

###### maxClusterSize?

`number`

Largest cluster 'eom' may select (null: no limit).

###### metric?

`"euclidean"` \| `"manhattan"` \| `"chebyshev"`

###### minClusterSize?

`number`

Smallest group counted as a cluster.

###### minSamples?

`number`

Neighbours defining a point's core distance,
  the point itself included; null means `minClusterSize`.

#### Returns

`HDBSCAN`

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

### condensedTree

> **condensedTree**: `any`

Defined in: [ml/estimators/HDBSCAN.js:93](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L93)

***

### coreDistances

> **coreDistances**: `any`

Defined in: [ml/estimators/HDBSCAN.js:91](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L91)

***

### fitted

> **fitted**: `boolean`

Defined in: [ml/estimators/HDBSCAN.js:49](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L49)

#### Inherited from

`Estimator.fitted`

***

### labels

> **labels**: `any`

Defined in: [ml/estimators/HDBSCAN.js:87](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L87)

***

### model

> **model**: `any`

Defined in: [ml/estimators/HDBSCAN.js:48](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L48)

***

### nClusters

> **nClusters**: `any`

Defined in: [ml/estimators/HDBSCAN.js:89](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L89)

***

### nNoise

> **nNoise**: `any`

Defined in: [ml/estimators/HDBSCAN.js:90](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L90)

***

### params

> **params**: `any`

Defined in: [core/estimators/estimator.js:36](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L36)

#### Inherited from

`Estimator.params`

***

### probabilities

> **probabilities**: `any`

Defined in: [ml/estimators/HDBSCAN.js:88](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L88)

***

### singleLinkageTree

> **singleLinkageTree**: `any`

Defined in: [ml/estimators/HDBSCAN.js:92](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L92)

***

### stabilities

> **stabilities**: `any`

Defined in: [ml/estimators/HDBSCAN.js:94](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L94)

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

### \_setModel()

> **\_setModel**(`model`): `void`

Defined in: [ml/estimators/HDBSCAN.js:85](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L85)

#### Parameters

##### model

`any`

#### Returns

`void`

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

> **fit**(`X`): `HDBSCAN`

Defined in: [ml/estimators/HDBSCAN.js:71](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L71)

Fit the model.

#### Parameters

##### X

`any`

Numeric rows (n samples × p features), an array of
  records, or a declarative `{ data, columns, omit_missing }` object (rows with missing
  values in `columns` are dropped by default).

#### Returns

`HDBSCAN`

The fitted estimator.

#### Overrides

`Estimator.fit`

***

### fitPredict()

> **fitPredict**(`X`): `number`[]

Defined in: [ml/estimators/HDBSCAN.js:81](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L81)

Fit the model and return its labels.

#### Parameters

##### X

`any`

Data, as for `fit`.

#### Returns

`number`[]

Cluster labels, -1 for noise.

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

> **setParams**(`params?`): `HDBSCAN`

Defined in: [ml/estimators/HDBSCAN.js:57](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L57)

Change options; they are checked as in the constructor and apply to the next `fit`.

#### Parameters

##### params?

`any` = `{}`

Options to change.

#### Returns

`HDBSCAN`

The estimator.

#### Overrides

`Estimator.setParams`

***

### summary()

> **summary**(): `any`

Defined in: [ml/estimators/HDBSCAN.js:102](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L102)

Summary of the fitted model.

#### Returns

`any`

Options, cluster and noise counts, and cluster sizes.

***

### toJSON()

> **toJSON**(): `any`

Defined in: [ml/estimators/HDBSCAN.js:121](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L121)

Serialize the estimator (options and fitted results) to plain JSON.

#### Returns

`any`

JSON-safe object; restore it with `HDBSCAN.fromJSON`.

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

> `static` **fromJSON**(`obj?`): `HDBSCAN`

Defined in: [ml/estimators/HDBSCAN.js:142](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/HDBSCAN.js#L142)

Restore an estimator saved with `toJSON`.

#### Parameters

##### obj?

`any` = `{}`

Output of `toJSON` (or its JSON text, parsed).

#### Returns

`HDBSCAN`

The restored estimator.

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
