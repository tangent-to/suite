---
title: "effectPlot"
---

> **effectPlot**(`model`, `variable`, `data`, `options?`): `any`

Defined in: [plot/diagnostics.js:255](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/diagnostics.js#L255)

Predicted response across one predictor, the others at their means, over
the observed data, as a plot specification like `residualPlot`'s.

## Parameters

### model

`any`

Fitted `stats.GLM` (numeric predictors)

### variable

`string`

Predictor name

### data

`any`[]

Rows the model was fitted on

### options?

`any` = `{}`

Merged into the specification, as `residualPlot`'s; `grid` (50) is the number of
  predictor values predicted

## Returns

`any`

Plot specification with a `show(Plot)` method
