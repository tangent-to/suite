---
title: "permutationTest"
---

> **permutationTest**(`model`, `options?`): `any`

Defined in: [mva/rda.js:383](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/rda.js#L383)

Permutation test of the global RDA (equivalent to vegan's
`anova.cca(model)`): tests H0 that the constraints explain no more response
variance than expected by chance, by permuting the response rows.

pseudo-F is `(constrained inertia / dfModel) / (residual inertia /
dfResidual)`, `dfModel` the rank of the constraints, as vegan; the p-value
is `(1 + #{F* >= F}) / (permutations + 1)`; inertias use the n - 1 divisor,
as vegan's "Variance" column.

## Parameters

### model

`any`

A constrained RDA model from fit().

### options?

#### permutations?

`number`

Number of row permutations.

#### seed?

`number`

Seed for reproducibility.

## Returns

`any`

{ pseudoF, pValue, permutations, dfModel, dfResidual,
  constrainedInertia, residualInertia, totalInertia, constrainedProportion, eigenvalues }
