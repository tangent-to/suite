---
title: "pairwiseLRT"
---

> **pairwiseLRT**(`models`, `_options?`): `object`

Defined in: [stats/model\_comparison.js:216](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/model_comparison.js#L216)

Likelihood ratio tests between every pair of fitted `stats.GLM` models,
skipping pairs that cannot be tested.

## Parameters

### models

`any`[]

Fitted GLMs, at least two

### \_options?

`any` = `{}`

## Returns

`object`

`results`: `likelihoodRatioTest`'s output with the
  indices `model1`, `model2`, `nested`, `full`

### results

> **results**: `any`[]

### table

> **table**: `any`[]
