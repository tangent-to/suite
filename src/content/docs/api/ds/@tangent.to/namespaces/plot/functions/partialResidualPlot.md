---
title: "partialResidualPlot"
---

> **partialResidualPlot**(`model`, `variable`, `X`, `options?`): `any`

Defined in: [plot/diagnostics.js:322](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/diagnostics.js#L322)

Partial residual (component + residual) plot of one predictor of a fitted
`stats.GLM`, as a plot specification like `residualPlot`'s.

## Parameters

### model

`any`

Fitted `stats.GLM`

### variable

`string`

Predictor name

### X

`number`[][]

Predictor matrix the model was fitted on, columns in the model's order

### options?

`any` = `{}`

Merged into the specification, as `residualPlot`'s

## Returns

`any`

Plot specification with a `show(Plot)` method
