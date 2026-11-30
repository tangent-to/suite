---
title: "modelSelectionPlot"
---

> **modelSelectionPlot**(`models`, `options?`): `object`

Defined in: [stats/model\_comparison.js:288](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/model_comparison.js#L288)

Bar-chart specifications of the models' AIC or BIC and of their difference from the best.

## Parameters

### models

`any`[]

Fitted `stats.GLM` models

### options?

#### criterion?

`"aic"` \| `"bic"` \| `"both"`

`'both'` plots AIC, as `compareModels` ranks by it

#### height?

`number`

#### width?

`number`

## Returns

`object`

Two plot specifications
  (`{ marks: [{ mark: 'barY', ... }], ... }`), their data and `compareModels`'s best

### best

> **best**: `any`

### criterion

> **criterion**: `any`

### data

> **data**: `any`[]

### delta

> **delta**: `any`
