---
title: "logLoss"
---

> **logLoss**(`yTrue`, `yPred`, `epsilon?`): `number`

Defined in: [ml/loss.js:53](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/loss.js#L53)

Binary Cross-Entropy Loss (Log Loss)

## Parameters

### yTrue

`number`[]

True labels (0 or 1)

### yPred

`number`[]

Predicted probabilities

### epsilon?

`number` = `1e-15`

Small value to avoid log(0)

## Returns

`number`
