---
title: "crossValidate"
---

> **crossValidate**(`modelFactory`, `X`, `y`, `options?`): `object`

Defined in: [stats/model\_comparison.js:524](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/model_comparison.js#L524)

K-fold prediction error (lower is better) of `modelFactory()`'s models,
fitted with `fit(X, y)`; `ml.validation.crossValidate` takes any score.

## Parameters

### modelFactory

() => `object`

Returns a new unfitted model, such as `() => new stats.GLM()`

### X

`any`[][]

Predictor matrix

### y

`number`[]

Response

### options?

#### folds?

(`number`[] \| \{ `testIndices`: `number`[]; `trainIndices`: `number`[]; \})[]

Folds to use
  instead (an array of test indices, or index pairs)

#### k?

`number`

Folds

#### metric?

`"mse"` \| `"mae"` \| `"rmse"` \| `"deviance"`

`'deviance'` is the sum of squared errors

#### seed?

`number`

#### shuffle?

`boolean`

## Returns

`object`

### k

> **k**: `number`

### mean

> **mean**: `number`

### metric

> **metric**: `string`

### scores

> **scores**: `number`[]

### std

> **std**: `number`
