---
title: "crossValidateModels"
---

> **crossValidateModels**(`modelFactories`, `X`, `y`, `options?`): `object`

Defined in: [stats/model\_comparison.js:593](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/model_comparison.js#L593)

`crossValidate` for several models on the same folds, sorted by mean score (lowest first).

## Parameters

### modelFactories

() => `object`[]

### X

`any`[][]

### y

`number`[]

### options?

`any` = `{}`

As `crossValidate`'s

## Returns

`object`

`results`: `crossValidate`'s output
  with `model` ('Model 1', ...)

### best

> **best**: `any`

### results

> **results**: `any`[]

### table

> **table**: `any`[]
