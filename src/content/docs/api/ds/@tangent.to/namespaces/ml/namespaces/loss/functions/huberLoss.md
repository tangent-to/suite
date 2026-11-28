---
title: "huberLoss"
---

> **huberLoss**(`yTrue`, `yPred`, `delta?`): `number`

Defined in: [ml/loss.js:120](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/loss.js#L120)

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
