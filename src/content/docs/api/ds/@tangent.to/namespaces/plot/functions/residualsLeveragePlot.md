---
title: "residualsLeveragePlot"
---

> **residualsLeveragePlot**(`model`, `options?`): `any`

Defined in: [plot/diagnostics.js:160](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/diagnostics.js#L160)

Residuals against leverage of a fitted `stats.GLM`, as R's `plot.lm`
panel 5 (`which = 5`), as a plot specification like `residualPlot`'s:
standardized Pearson residuals (R's `rstandard(type = 'pearson')`) against
the hat values of the IRLS weights (R's `hatvalues()`), with the contours
of Cook's distance at 0.5 and 1 (`sqrt(c p (1 - h) / h)` for `p`
coefficients) and the three rows of largest Cook's distance (R's
`cooks.distance()`) labelled with their index. Rows with a hat value of 1
are left out, as R does. The values come from `model.influence()`.

## Parameters

### model

`any`

Fitted `stats.GLM` (fixed effects, one response)

### options?

`any` = `{}`

Merged into the specification, as `residualPlot`'s

## Returns

`any`

Plot specification with a `show(Plot)` method
