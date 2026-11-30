---
title: "plotCalibration"
---

> **plotCalibration**(`yTrue`, `yProb`, `options?`): `any`

Defined in: [plot/classification.js:337](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/classification.js#L337)

Calibration curve: mean predicted probability against observed frequency
per bin, as a plot specification; `.show(Plot)` renders it.

## Parameters

### yTrue

`number`[]

True binary labels (0 or 1)

### yProb

`number`[]

Predicted probabilities

### options?

Defaults 500, 500, 10

#### height?

`number` = `500`

#### nBins?

`number` = `10`

#### width?

`number` = `500`

## Returns

`any`

Plot specification with a `show(Plot)` method
