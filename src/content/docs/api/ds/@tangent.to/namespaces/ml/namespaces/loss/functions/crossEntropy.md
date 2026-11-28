---
title: "crossEntropy"
---

> **crossEntropy**(`yTrue`, `yPred`, `epsilon?`): `number`

Defined in: [ml/loss.js:77](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/loss.js#L77)

Categorical Cross-Entropy Loss

## Parameters

### yTrue

`number`[][]

One-hot encoded true labels

### yPred

`number`[][]

Predicted probabilities

### epsilon?

`number` = `1e-15`

Small value to avoid log(0)

## Returns

`number`
