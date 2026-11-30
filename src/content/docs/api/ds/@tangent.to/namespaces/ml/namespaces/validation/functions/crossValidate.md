---
title: "crossValidate"
---

> **crossValidate**(`fitFn`, `scoreFn`, `X`, `y?`, `folds?`, `options?`): \{ `meanScore`: `number`; `metadata?`: `any`; `nFolds`: `number`; `scores`: `number`[]; `stdScore`: `number`; `tableFolds?`: `any`[]; \} \| `Promise`\<`any`\>

Defined in: [ml/validation.js:590](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/validation.js#L590)

Cross-validate a model: fit on each fold's training rows, score on its test
rows (5 unshuffled folds by default).

Call it as `crossValidate(fitFn, scoreFn, X, y, folds?, options?)` on
arrays, or `crossValidate(fitFn, scoreFn, { data, X, y }, { k, shuffle,
folds, workers })` on a table (then `metadata` and `tableFolds` carry the
encoders and per-fold rows).

With `workers` (an integer above 1, or 'auto') it returns a Promise of the
same result: MLPRegressor fold fits (also inside a Pipeline) run in parallel
through `nn.fitMany` (nn 0.2 or later), bit for bit the sequential results;
other estimators fit in this thread.

## Parameters

### fitFn

(`XTrain`, `yTrain`) => `any`

Fits a model given (XTrain, yTrain) and returns the model

### scoreFn

(`model`, `XTest`, `yTest`) => `number`

Scores a model given (model, XTest, yTest) and returns a number

### X

`any`

Design matrix (n × p) or a table descriptor ({ data, X, y, encoders? })

### y?

`any` = `null`

Response vector, or options object when X is a table descriptor

### folds?

`any` = `null`

Optional fold definitions (each with trainIndices/testIndices), or options; defaults to k-fold

### options?

#### workers?

`number` \| `"auto"`

Fit nn-backed folds in this many workers

## Returns

\{ `meanScore`: `number`; `metadata?`: `any`; `nFolds`: `number`; `scores`: `number`[]; `stdScore`: `number`; `tableFolds?`: `any`[]; \} \| `Promise`\<`any`\>

Cross-validation results (a Promise with `workers`)

## Example

```ts
const fit = (X, y) => new ml.KNNRegressor({ k: 3 }).fit(X, y);
const score = (model, X, y) => ml.metrics.r2(y, model.predict(X));
const cv = ml.validation.crossValidate(fit, score, { data: rows, X: ['x1', 'x2'], y: 'y' }, { k: 4, shuffle: true });
cv.scores;      // 4 R² values, one per fold
cv.meanScore;   // their mean; cv.stdScore their population sd
```
