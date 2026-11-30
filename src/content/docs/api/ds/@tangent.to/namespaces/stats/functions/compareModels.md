---
title: "compareModels"
---

> **compareModels**(`models`, `options?`): `object`

Defined in: [stats/model\_comparison.js:25](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/model_comparison.js#L25)

Compare fitted `stats.GLM` models by AIC and BIC (warns when they were fitted
to different numbers of rows).

## Parameters

### models

`any`[]

Fitted GLMs, named by their formula

### options?

#### criterion?

`"aic"` \| `"bic"` \| `"both"`

Sort key and best model (`'both'` sorts and picks
  by AIC, and `best.criterion` is `'aic'`)

#### sort?

`boolean`

## Returns

`object`

`comparison`: per model `name`, `formula`, `family`, `n`, `df`, `logLik`, `aic`, `bic`,
  `deviance`, `pseudoR2`, `deltaAIC`, `deltaBIC`, `aicWeight` (unnormalized); `table`: the same as display rows

### best

> **best**: `object`

#### best.criterion

> **criterion**: `string`

#### best.name

> **name**: `string`

#### best.value

> **value**: `number`

### comparison

> **comparison**: `any`[]

### table

> **table**: `any`[]

### warning

> **warning**: `string`
