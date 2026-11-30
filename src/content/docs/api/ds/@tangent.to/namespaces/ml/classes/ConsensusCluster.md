---
title: "ConsensusCluster"
---

Defined in: [clustering/ConsensusCluster.js:67](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L67)

Consensus of several clusterings by evidence accumulation (Fred & Jain 2005).

Each estimator is fitted to the same numeric rows: `fit(X)` on a matrix, or
on a table, `fit({ data, columns })` (rows or an Arquero table; without
`columns`, its numeric columns), rows with a missing value dropped. Pairs of
rows clustered together by at least a `threshold` share of them are linked,
and the connected groups are the consensus clusters. After `fit`: `labels`,
`coAssocMatrix`, `nClusters`, `agreementScore`, and `getConsensusStrength()`,
`getClusterStrength()`, `getEstimatorAgreement()`, `summary()`. Example
estimators: `[new ml.KMeans({ k: 3, seed: 1 }), new ml.HCA({ k: 3 })]`.

## Extends

- `Estimator`

## Constructors

### Constructor

> **new ConsensusCluster**(`options?`): `ConsensusCluster`

Defined in: [clustering/ConsensusCluster.js:74](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L74)

#### Parameters

##### options?

###### estimators

`any`[]

Clustering estimators (each with `labels` after `fit`, or `predict`)

###### linkage?

`string`

Stored only; the final step is always connected components (single linkage)

###### threshold?

`number`

Share of estimators (0-1) that must cluster two rows together to link them

#### Returns

`ConsensusCluster`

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

### coAssocMatrix

> **coAssocMatrix**: `any`[][]

Defined in: [clustering/ConsensusCluster.js:88](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L88)

***

### estimatorLabels

> **estimatorLabels**: `any`[]

Defined in: [clustering/ConsensusCluster.js:93](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L93)

***

### estimatorNames

> **estimatorNames**: `any`[]

Defined in: [clustering/ConsensusCluster.js:92](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L92)

***

### estimators

> **estimators**: `any`[]

Defined in: [clustering/ConsensusCluster.js:85](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L85)

***

### fitted

> **fitted**: `boolean`

Defined in: [core/estimators/estimator.js:37](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L37)

#### Inherited from

`Estimator.fitted`

***

### labels

> **labels**: `any`[]

Defined in: [clustering/ConsensusCluster.js:89](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L89)

***

### linkage

> **linkage**: `string`

Defined in: [clustering/ConsensusCluster.js:87](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L87)

***

### params

> **params**: `any`

Defined in: [core/estimators/estimator.js:36](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L36)

#### Inherited from

`Estimator.params`

***

### threshold

> **threshold**: `number`

Defined in: [clustering/ConsensusCluster.js:86](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L86)

***

### X\_train

> **X\_train**: `any`

Defined in: [clustering/ConsensusCluster.js:90](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L90)

## Accessors

### agreementScore

#### Get Signature

> **get** **agreementScore**(): `number`

Defined in: [clustering/ConsensusCluster.js:306](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L306)

Get overall agreement score
Measures how consistent the input clusterings are

##### Returns

`number`

Score between 0 (no agreement) and 1 (perfect agreement)

***

### nClusters

#### Get Signature

> **get** **nClusters**(): `number`

Defined in: [clustering/ConsensusCluster.js:288](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L288)

Get number of clusters (excluding noise)

##### Returns

`number`

***

### nNoise

#### Get Signature

> **get** **nNoise**(): `number`

Defined in: [clustering/ConsensusCluster.js:296](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L296)

Get number of noise points

##### Returns

`number`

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

> **fit**(`X`): `ConsensusCluster`

Defined in: [clustering/ConsensusCluster.js:101](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L101)

Fit consensus clustering

#### Parameters

##### X

`any`

Data to cluster: numeric rows, `{ data, columns }`, row objects or an Arquero table

#### Returns

`ConsensusCluster`

#### Overrides

`Estimator.fit`

***

### getClusterStrength()

> **getClusterStrength**(): `any`

Defined in: [clustering/ConsensusCluster.js:262](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L262)

Get average consensus strength per cluster

#### Returns

`any`

{cluster: avgStrength}

***

### getConsensusStrength()

> **getConsensusStrength**(): `number`[]

Defined in: [clustering/ConsensusCluster.js:227](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L227)

Get consensus strength for each sample
Higher values = stronger agreement across models

#### Returns

`number`[]

Strength scores between 0 and 1

***

### getEstimatorAgreement()

> **getEstimatorAgreement**(): `object`[]

Defined in: [clustering/ConsensusCluster.js:330](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L330)

Each estimator's agreement with the consensus: `ari` is the adjusted Rand
index (Hubert & Arabie 1985, as scikit-learn's `adjusted_rand_score`),
noise (-1) counted as one more cluster; 1 is the same partition, 0 the
agreement expected by chance.

#### Returns

`object`[]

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

> **setParams**(`params?`): `ConsensusCluster`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`ConsensusCluster`

#### Inherited from

`Estimator.setParams`

***

### summary()

> **summary**(): `any`

Defined in: [clustering/ConsensusCluster.js:355](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L355)

Counts and agreement of the fit.

#### Returns

`any`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [clustering/ConsensusCluster.js:386](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L386)

Labels, co-association matrix and each estimator's labels as a plain
object (the estimators themselves are not saved).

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

> `static` **fromJSON**(`obj`): `ConsensusCluster`

Defined in: [clustering/ConsensusCluster.js:406](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/clustering/ConsensusCluster.js#L406)

Restore the results of `toJSON()`: labels, strengths, agreement and
summary work; `fit` does not, the estimators not being saved.

#### Parameters

##### obj

`any`

#### Returns

`ConsensusCluster`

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
