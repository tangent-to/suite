---
title: "Recipe"
---

Defined in: [ml/recipe.js:95](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L95)

Preprocessing steps declared by chaining (impute, encode, scale, filter,
reduce, resample, select, split), run with `prep()` and applied to new data
with `bake()`; every step's output stays inspectable.

As R's recipes: with `split()`, `prep()` splits the rows first, fits the
steps (scaling, imputation, PCA, ...) on the training rows only, then
applies them to the test rows as `bake()` does. Row filters (`clean`,
`removeOutliers`) and resampling (`upsample`, `downsample`) apply to the
training rows only: `bake()` and the test rows skip them (recipes'
`skip = TRUE`).

## Example

```ts
const r = ml.recipe({ data: rows, X: ['age', 'price', 'category'], y: 'target' })
  .oneHot(['category'])
  .scale(['age', 'price'])
  .split({ ratio: 0.7, seed: 42 });
const { train, test, transformers, steps } = r.prep(); // train: { data, X, y }
const baked = r.bake(newRows);                         // { data, X, y, steps }
```

## Constructors

### Constructor

> **new Recipe**(`spec`): `Recipe`

Defined in: [ml/recipe.js:102](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L102)

#### Parameters

##### spec

###### data

`any`[]

Row objects

###### X

`string` \| `string`[]

Feature columns

###### y?

`string`

Target column

#### Returns

`Recipe`

## Properties

### \_prepared

> **\_prepared**: `boolean`

Defined in: [ml/recipe.js:107](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L107)

***

### \_splitResult

> **\_splitResult**: `object`

Defined in: [ml/recipe.js:1495](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1495)

#### test

> **test**: `object` = `testView`

##### test.columns

> **columns**: `any`

##### test.data

> **data**: `any`[] = `prepared.rows`

##### test.indices

> **indices**: `any`

##### test.metadata

> **metadata**: `object`

##### test.metadata.columns

> **columns**: `any`

##### test.metadata.encoders

> **encoders**: \{ \} \| \{ \} = `prepared.encoders`

##### test.metadata.filteredRows

> **filteredRows**: `any`[] = `prepared.rows`

##### test.metadata.totalRows

> **totalRows**: `number` = `prepared.rows.length`

##### test.X

> **X**: `any`[][] = `prepared.X`

##### test.y

> **y**: `any`

#### train

> **train**: `object` = `trainView`

##### train.columns

> **columns**: `any`

##### train.data

> **data**: `any`[] = `prepared.rows`

##### train.indices

> **indices**: `any`

##### train.metadata

> **metadata**: `object`

##### train.metadata.columns

> **columns**: `any`

##### train.metadata.encoders

> **encoders**: \{ \} \| \{ \} = `prepared.encoders`

##### train.metadata.filteredRows

> **filteredRows**: `any`[] = `prepared.rows`

##### train.metadata.totalRows

> **totalRows**: `number` = `prepared.rows.length`

##### train.X

> **X**: `any`[][] = `prepared.X`

##### train.y

> **y**: `any`

***

### \_stepOutputs

> **\_stepOutputs**: (\{ `name`: `any`; `output`: `any`[]; `transformer`: `any`; \} \| \{ `name`: `any`; `output`: `any`[]; `transformer?`: `undefined`; \})[]

Defined in: [ml/recipe.js:1481](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1481)

***

### \_transformers

> **\_transformers**: `object`

Defined in: [ml/recipe.js:108](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L108)

***

### initialData

> **initialData**: `any`[]

Defined in: [ml/recipe.js:103](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L103)

***

### splitConfig

> **splitConfig**: `object`

Defined in: [ml/recipe.js:1400](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1400)

#### ratio

> **ratio**: `number`

#### seed

> **seed**: `number`

#### shuffle

> **shuffle**: `boolean`

***

### steps

> **steps**: `any`[]

Defined in: [ml/recipe.js:106](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L106)

***

### X

> **X**: `string`[]

Defined in: [ml/recipe.js:104](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L104)

***

### y

> **y**: `string`

Defined in: [ml/recipe.js:105](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L105)

## Methods

### bake()

> **bake**(`data`): `object`

Defined in: [ml/recipe.js:1589](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1589)

Apply the steps to new data with the transformers fitted by `prep()`;
row filters and resampling are skipped (recipes' `skip = TRUE`), so every
new row comes back.

#### Parameters

##### data

`any`[]

#### Returns

`object`

##### data

> **data**: `any`[]

##### steps

> **steps**: `object`[]

##### X

> **X**: `string`[]

##### y

> **y**: `string`

***

### binContinuous()

> **binContinuous**(`column`, `options?`): `Recipe`

Defined in: [ml/recipe.js:951](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L951)

Bin a numeric column into categories.

#### Parameters

##### column

`string`

##### options?

###### bins?

`number` = `5`

###### labels?

`string`[] = `null`

#### Returns

`Recipe`

this

***

### clean()

> **clean**(`validCategories`): `Recipe`

Defined in: [ml/recipe.js:147](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L147)

Drop rows whose value in a column is missing or not among the valid ones
(training rows only: `bake()` and the test rows skip this step).

#### Parameters

##### validCategories

`{ column: [valid values] }`

#### Returns

`Recipe`

this

***

### clipOutliers()

> **clipOutliers**(`columns`, `options?`): `Recipe`

Defined in: [ml/recipe.js:759](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L759)

Clip values outside the quartiles ± `multiplier` × IQR.

#### Parameters

##### columns

`string`[]

##### options?

###### multiplier?

`number` = `1.5`

#### Returns

`Recipe`

this

***

### createInteractions()

> **createInteractions**(`columns`): `Recipe`

Defined in: [ml/recipe.js:844](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L844)

Add the pairwise products of the columns (`a_x_b`).

#### Parameters

##### columns

`string`[]

#### Returns

`Recipe`

this

***

### createPolynomial()

> **createPolynomial**(`columns`, `options?`): `Recipe`

Defined in: [ml/recipe.js:900](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L900)

Add powers of each column up to `degree` (`age^2`, ...).

#### Parameters

##### columns

`string`[]

##### options?

###### degree?

`number` = `2`

#### Returns

`Recipe`

this

***

### downsample()

> **downsample**(`options?`): `Recipe`

Defined in: [ml/recipe.js:1125](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1125)

Undersample the majority classes of `y` (training rows only: `bake()` and
the test rows skip this step).

#### Parameters

##### options?

###### seed?

`number` = `null`

###### strategy?

`"balance"` \| `"ratio"` = `'balance'`

###### targetRatio?

`number` = `1.0`

Majority size relative to the minority (`'ratio'`)

#### Returns

`Recipe`

this

***

### imputeIterative()

> **imputeIterative**(`columns`, `options?`): `Recipe`

Defined in: [ml/recipe.js:684](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L684)

Fill missing values by chained equations (MICE).

#### Parameters

##### columns

`string`[]

##### options?

###### maxIter?

`number` = `10`

###### tol?

`number` = `0.001`

#### Returns

`Recipe`

this

***

### imputeKNN()

> **imputeKNN**(`columns`, `options?`): `Recipe`

Defined in: [ml/recipe.js:648](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L648)

Fill missing values from the k nearest neighbours.

#### Parameters

##### columns

`string`[]

##### options?

###### k?

`number` = `5`

#### Returns

`Recipe`

this

***

### imputeMean()

> **imputeMean**(`columns`): `Recipe`

Defined in: [ml/recipe.js:550](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L550)

Fill missing values with the column mean.

#### Parameters

##### columns

`string`[]

#### Returns

`Recipe`

this

***

### imputeMedian()

> **imputeMedian**(`columns`): `Recipe`

Defined in: [ml/recipe.js:582](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L582)

Fill missing values with the column median.

#### Parameters

##### columns

`string`[]

#### Returns

`Recipe`

this

***

### imputeMode()

> **imputeMode**(`columns`): `Recipe`

Defined in: [ml/recipe.js:614](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L614)

Fill missing values with the most frequent value.

#### Parameters

##### columns

`string`[]

#### Returns

`Recipe`

this

***

### lda()

> **lda**(`options?`): `Recipe`

Defined in: [ml/recipe.js:370](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L370)

Replace columns by their linear discriminants of `y`.

#### Parameters

##### options?

###### columns

`string`[]

###### nComponents?

`number` = `null`

###### scale?

`boolean` = `false`

#### Returns

`Recipe`

this

***

### oneHot()

> **oneHot**(`columns`, `options?`): `Recipe`

Defined in: [ml/recipe.js:175](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L175)

One-hot encode categorical columns (they are replaced in `X` by the dummies).

#### Parameters

##### columns

`string`[]

##### options?

###### dropFirst?

`boolean` = `true`

Drop the first category's column

###### prefix?

`boolean` = `true`

Name the dummies `column_category`

#### Returns

`Recipe`

this

***

### parseNumeric()

> **parseNumeric**(`columns`): `Recipe`

Defined in: [ml/recipe.js:116](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L116)

Convert string columns to numbers.

#### Parameters

##### columns

`string`[]

#### Returns

`Recipe`

this

***

### pca()

> **pca**(`options?`): `Recipe`

Defined in: [ml/recipe.js:283](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L283)

Replace columns by their principal components.

#### Parameters

##### options?

###### center?

`boolean` = `true`

###### columns

`string`[]

###### nComponents?

`number` = `null`

All when null

###### scale?

`boolean` = `true`

#### Returns

`Recipe`

this

***

### prep()

> **prep**(): `object`

Defined in: [ml/recipe.js:1413](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1413)

Split the recipe's data (if `split()` was called), fit the steps on the
training rows, then apply them to the test rows as `bake()` does (row
filters and resampling skipped). `steps` holds each step's output on the
training rows; `split.train.indices` and `split.test.indices` are the
rows of the recipe's data in each set.

#### Returns

`object`

##### split

> **split**: `any`

##### steps

> **steps**: `object`[]

##### test

> **test**: `object`

###### test.data

> **data**: `any`[]

###### test.X

> **X**: `string`[]

###### test.y

> **y**: `string`

##### train

> **train**: `object`

###### train.data

> **data**: `any`[]

###### train.X

> **X**: `string`[]

###### train.y

> **y**: `string`

##### transformers

> **transformers**: `any`

***

### rda()

> **rda**(`options?`): `Recipe`

Defined in: [ml/recipe.js:461](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L461)

Redundancy analysis of response columns on predictor columns, as new axis columns.

#### Parameters

##### options?

###### nComponents?

`number` = `null`

###### predictors

`string`[]

###### response

`string`[]

###### scale?

`boolean` = `false`

#### Returns

`Recipe`

this

***

### removeOutliers()

> **removeOutliers**(`columns`, `options?`): `Recipe`

Defined in: [ml/recipe.js:722](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L722)

Drop the rows detected as outliers on these columns (training rows only:
`bake()` and the test rows skip this step).

#### Parameters

##### columns

`string`[]

##### options?

###### contamination?

`number` = `0.1`

Expected share of outliers

###### method?

`"isolation_forest"` \| `"lof"` \| `"mahalanobis"` = `'isolation_forest'`

#### Returns

`Recipe`

this

***

### scale()

> **scale**(`columns`, `options?`): `Recipe`

Defined in: [ml/recipe.js:245](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L245)

Scale numeric columns.

#### Parameters

##### columns

`string`[]

##### options?

###### method?

`"standard"` \| `"minmax"` = `'standard'`

#### Returns

`Recipe`

this

***

### selectByCorrelation()

> **selectByCorrelation**(`options?`): `Recipe`

Defined in: [ml/recipe.js:1282](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1282)

Drop features of `X` whose absolute correlation with another exceeds `threshold`.

#### Parameters

##### options?

###### threshold?

`number` = `0.95`

#### Returns

`Recipe`

this

***

### selectByVariance()

> **selectByVariance**(`options?`): `Recipe`

Defined in: [ml/recipe.js:1200](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1200)

Drop features of `X` whose variance is at most `threshold`.

#### Parameters

##### options?

###### threshold?

`number` = `0.0`

#### Returns

`Recipe`

this

***

### split()

> **split**(`options?`): `Recipe`

Defined in: [ml/recipe.js:1399](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1399)

Split into train and test sets at `prep()`, before the other steps: they
are fitted on the training rows and applied to the test rows.

#### Parameters

##### options?

###### ratio?

`number` = `0.7`

Training share

###### seed?

`number` = `null`

###### shuffle?

`boolean` = `true`

#### Returns

`Recipe`

this

***

### summary()

> **summary**(): `string`

Defined in: [ml/recipe.js:1608](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1608)

The steps as text.

#### Returns

`string`

***

### upsample()

> **upsample**(`options?`): `Recipe`

Defined in: [ml/recipe.js:1062](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/recipe.js#L1062)

Oversample minority classes of `y` by duplicating rows (training rows only:
`bake()` and the test rows skip this step).

#### Parameters

##### options?

###### seed?

`number` = `null`

###### targetRatio?

`number` = `1.0`

Minority size as a share of the majority's

#### Returns

`Recipe`

this
