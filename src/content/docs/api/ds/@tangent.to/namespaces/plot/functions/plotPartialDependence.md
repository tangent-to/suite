---
title: "plotPartialDependence"
---

> **plotPartialDependence**(`pdResult`, `options?`): `any`

Defined in: [plot/utils.js:134](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/utils.js#L134)

Partial dependence curve, as a plot specification; `.show(Plot)` renders it.

## Parameters

### pdResult

`any`

`ml.interpret.partialDependence()`'s result

### options?

Defaults 640, 400, the feature

#### featureName?

`string` = `null`

#### height?

`number` = `400`

#### width?

`number` = `640`

## Returns

`any`

Plot specification with a `show(Plot)` method
