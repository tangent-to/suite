---
title: "plotLearningCurve"
---

> **plotLearningCurve**(`lcResult`, `options?`): `any`

Defined in: [plot/utils.js:365](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/utils.js#L365)

Learning curve: train and test scores against training size, as a plot
specification; `.show(Plot)` renders it.

## Parameters

### lcResult

`any`

`ml.interpret.learningCurve()`'s result

### options?

Defaults 640, 400

#### height?

`number` = `400`

#### width?

`number` = `640`

## Returns

`any`

Plot specification with a `show(Plot)` method
