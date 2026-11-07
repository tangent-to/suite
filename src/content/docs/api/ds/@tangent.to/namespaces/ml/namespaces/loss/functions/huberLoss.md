---
title: "huberLoss"
---

> **huberLoss**(`yTrue`, `yPred`, `delta?`): `number`

Defined in: [ml/loss.js:120](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/ml/loss.js#L120)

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
