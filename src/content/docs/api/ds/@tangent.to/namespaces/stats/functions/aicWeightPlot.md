---
title: "aicWeightPlot"
---

> **aicWeightPlot**(`models`, `options?`): `any`

Defined in: [stats/model\_comparison.js:375](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/model_comparison.js#L375)

Bar-chart specification of the models' normalized Akaike weights.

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

Plot specification (`{ marks: [{ mark: 'barY', ... }], ... }`)
