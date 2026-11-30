---
title: "plotConfusionMatrix"
---

> **plotConfusionMatrix**(`yTrue`, `yPred`, `options?`): `any`

Defined in: [plot/classification.js:229](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/classification.js#L229)

Confusion matrix heatmap, as a plot specification; `.show(Plot)` renders it.

## Parameters

### yTrue

`any`[]

True labels

### yPred

`any`[]

Predicted labels

### options?

Defaults 500,
  500, false (counts; true: proportions per true class); `labels` renames the sorted classes

#### height?

`number` = `500`

#### labels?

`any`[] = `null`

#### normalize?

`boolean` = `false`

#### width?

`number` = `500`

## Returns

`any`

Plot specification with a `show(Plot)` method
