---
title: "diagnosticDashboard"
---

> **diagnosticDashboard**(`model`, `options?`): `any`[]

Defined in: [plot/diagnostics.js:233](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/diagnostics.js#L233)

The four diagnostic plots of a fitted `stats.GLM`: residual, Q-Q,
scale-location and residuals-leverage (R's `plot.lm` panel 5)
descriptions, in that order.

## Parameters

### model

`any`

Fitted `stats.GLM`

### options?

#### height?

`number`

#### width?

`number`

## Returns

`any`[]

Four plot specifications, each with a `show(Plot)` method
