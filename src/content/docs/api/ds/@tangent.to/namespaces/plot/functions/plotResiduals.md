---
title: "plotResiduals"
---

> **plotResiduals**(`residualData`, `options?`): `any`

Defined in: [plot/utils.js:244](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/utils.js#L244)

Residuals against fitted values, as a plot specification; `.show(Plot)` renders it.

## Parameters

### residualData

`any`

`ml.interpret.residualPlotData()`'s result

### options?

Defaults 640, 400, false

#### height?

`number` = `400`

#### standardized?

`boolean` = `false`

#### width?

`number` = `640`

## Returns

`any`

Plot specification with a `show(Plot)` method
