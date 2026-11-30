---
title: "likelihoodRatioTest"
---

> **likelihoodRatioTest**(`model1`, `model2`, `_options?`): `object`

Defined in: [stats/model\_comparison.js:141](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/model_comparison.js#L141)

Likelihood ratio test of two nested fitted `stats.GLM` models: twice the
log-likelihood difference against chi-squared (refuses different numbers of rows).

## Parameters

### model1

`any`

The smaller (nested) model

### model2

`any`

The larger model

### \_options?

`any` = `{}`

## Returns

`object`

`significant` is `pValue < 0.05`; `summary` is printable text

### df

> **df**: `number`

### model1

> **model1**: `object`

#### model1.df

> **df**: `number`

#### model1.logLik

> **logLik**: `number`

#### model1.name

> **name**: `string`

### model2

> **model2**: `object`

#### model2.df

> **df**: `number`

#### model2.logLik

> **logLik**: `number`

#### model2.name

> **name**: `string`

### pValue

> **pValue**: `number`

### significant

> **significant**: `boolean`

### statistic

> **statistic**: `number`

### summary

> **summary**: `string`
