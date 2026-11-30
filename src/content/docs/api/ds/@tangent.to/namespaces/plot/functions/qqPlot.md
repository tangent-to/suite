---
title: "qqPlot"
---

> **qqPlot**(`model`, `options?`): `any`

Defined in: [plot/diagnostics.js:118](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/diagnostics.js#L118)

Normal Q-Q plot of a fitted `stats.GLM`, R's `plot.lm` panel 2 for a `glm`:
the standardized deviance residuals (`rstandard`) against the normal
quantiles at R's `ppoints(n)`, as a plot specification like `residualPlot`'s.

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
  `{ theoretical, sample, index }` per row, in increasing order
