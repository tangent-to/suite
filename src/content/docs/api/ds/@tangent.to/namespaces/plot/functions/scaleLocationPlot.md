---
title: "scaleLocationPlot"
---

> **scaleLocationPlot**(`model`, `options?`): `any`

Defined in: [plot/diagnostics.js:89](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/diagnostics.js#L89)

Scale-location plot of a fitted `stats.GLM`, R's `plot.lm` panel 3 for a
`glm`: the square root of the absolute standardized deviance residuals
(`rstandard`) against the linear predictor, as a plot specification like
`residualPlot`'s.

## Parameters

### model

`any`

Fitted `stats.GLM`

### options?

`any` = `{}`

Merged into the specification, as `residualPlot`'s

## Returns

`any`

Plot specification with a `show(Plot)` method; `data.points` holds
  `{ predicted, sqrtAbsStdResid, index }` per row
