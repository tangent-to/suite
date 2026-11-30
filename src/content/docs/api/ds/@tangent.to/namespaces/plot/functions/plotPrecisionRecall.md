---
title: "plotPrecisionRecall"
---

> **plotPrecisionRecall**(`yTrue`, `yProb`, `options?`): `any`

Defined in: [plot/classification.js:123](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/classification.js#L123)

Precision-recall curve of a binary classifier, with its average precision,
as a plot specification; `.show(Plot)` renders it.

## Parameters

### yTrue

`number`[]

True binary labels (0 or 1)

### yProb

`number`[]

Predicted probabilities for positive class

### options?

Defaults 500, 500, true

#### height?

`number` = `500`

#### showBaseline?

`boolean` = `true`

#### width?

`number` = `500`

## Returns

`any`

Plot specification with a `show(Plot)` method
