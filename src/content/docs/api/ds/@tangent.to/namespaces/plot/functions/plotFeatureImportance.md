---
title: "plotFeatureImportance"
---

> **plotFeatureImportance**(`importances`, `options?`): `any`

Defined in: [plot/utils.js:91](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/utils.js#L91)

Bar plot of feature importances, as a plot specification; `.show(Plot)` renders it.

## Parameters

### importances

`any`[]

`ml.interpret.featureImportance()` or `coefficientImportance()`, sorted

### options?

Defaults 640, 400, 10

#### height?

`number` = `400`

#### topN?

`number` = `10`

#### width?

`number` = `640`

## Returns

`any`

Plot specification with a `show(Plot)` method
