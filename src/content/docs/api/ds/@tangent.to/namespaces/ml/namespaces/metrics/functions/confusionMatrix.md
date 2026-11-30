---
title: "confusionMatrix"
---

> **confusionMatrix**(`yTrue`, `yPred`): `any`

Defined in: [ml/metrics.js:110](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/metrics.js#L110)

Confusion matrix: rows the true labels, columns the predicted, both in
sorted order (numbers by value, strings in code-point order), as
classifiers' `classes_` and scikit-learn's `confusion_matrix`

## Parameters

### yTrue

`any`[]

True labels

### yPred

`any`[]

Predicted labels

## Returns

`any`

{matrix, labels}
