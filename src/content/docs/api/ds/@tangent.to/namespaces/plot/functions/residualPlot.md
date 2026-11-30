---
title: "residualPlot"
---

> **residualPlot**(`model`, `options?`): `any`

Defined in: [plot/diagnostics.js:39](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/diagnostics.js#L39)

Residuals against predicted values of a fitted `stats.GLM`, R's `plot.lm`
panel 1 for a `glm`: deviance residuals against the linear predictor
(the fitted values for a gaussian identity fit), as a plot specification;
`.show(Plot)` renders it with Observable Plot.

## Parameters

### model

`any`

Fitted `stats.GLM`

### options?

`any` = `{}`

Merged into the specification: `width` (640), `height` (400), `title`, ...

## Returns

`any`

Plot specification with a `show(Plot)` method; `data.points` holds
  `{ predicted, residual, index }` per row
