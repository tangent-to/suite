---
title: "adjustedRandIndex"
---

> **adjustedRandIndex**(`yTrue`, `yPred`): `number`

Defined in: [ml/metrics.js:338](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/metrics.js#L338)

Adjusted Rand Index, as scikit-learn's `adjusted_rand_score`: from the pair
confusion matrix of the two partitions (counted exactly, in integers),
`2 (tp tn - fn fp) / ((tp + fn)(fn + tn) + (tp + fp)(fp + tn))`. Two
partitions that agree on every pair score 1, degenerate ones included (one
cluster each, all singletons each, fewer than two rows).

## Parameters

### yTrue

`any`[]

True labels

### yPred

`any`[]

Predicted labels

## Returns

`number`

Adjusted Rand Index
