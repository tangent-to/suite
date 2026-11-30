---
title: "imputeMissing"
---

> **imputeMissing**(`mat`, `opts?`): `number`[][]

Defined in: [mva/composition.js:475](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L475)

Impute missing values in compositional data, respecting the simplex.

Missing cells (`null`, `undefined` or `NaN`) are filled by an EM-style
iteration in CLR space toward the CLR mean of the complete rows (all rows
when fewer than two), the observed parts kept; imputed values are strictly
positive. Zeros are not touched: see
[multiplicativeReplacement](multiplicativeReplacement.md).

## Parameters

### mat

`number`[][]

Composition with missing entries.

### opts?

#### maxIter?

`number` = `100`

Maximum EM iterations.

#### tol?

`number` = `1e-9`

Convergence tolerance on the CLR mean.

## Returns

`number`[][]

Completed, strictly-positive composition.
