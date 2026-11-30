---
title: "huberLoss"
---

> **huberLoss**(`yTrue`, `yPred`, `delta?`): `number`

Defined in: [ml/loss.js:120](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/loss.js#L120)

Huber Loss (robust to outliers)

## Parameters

### yTrue

`number`[]

True values

### yPred

`number`[]

Predicted values

### delta?

`number` = `1.0`

Threshold for switching from quadratic to linear

## Returns

`number`
