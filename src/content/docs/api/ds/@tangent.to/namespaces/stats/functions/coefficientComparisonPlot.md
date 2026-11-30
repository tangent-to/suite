---
title: "coefficientComparisonPlot"
---

> **coefficientComparisonPlot**(`models`, `options?`): `any`

Defined in: [stats/model\_comparison.js:417](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/model_comparison.js#L417)

Dot-and-interval plot specification comparing coefficients across models:
each model's coefficients (mixed models: fixed effects), named as in its
summary, with `confint()`'s Wald intervals. Multiclass models, which have
no single coefficient vector, are left out.

## Parameters

### models

`any`[]

Fitted `stats.GLM` models

### options?

#### height?

`number`

#### width?

`number`

## Returns

`any`

Plot specification (`{ marks, ... }`)
