---
title: "applyFormula"
---

> **applyFormula**(`formula`, `data`, `options?`): `any`

Defined in: [core/formula.js:578](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/formula.js#L578)

Apply formula to data to extract design matrix and response

Like R's default `na.action = na.omit`, rows with a missing value (null,
undefined or NaN) in any variable the formula uses, or whose model-frame
value comes out NaN (e.g. `log(-1)`), are dropped before the design matrix
is built. `rowIndices` lists the original rows that were kept and `omitted`
the ones that were dropped.

Columns of strings or booleans, and factor(x) / C(x) terms, are factors
coded as R's model.matrix: levels in code-point order (R's under
LC_COLLATE=C), treatment contrasts when the model has an intercept, one
column per level for the first factor without one. `xlevels` gives the
levels; passing it back codes new data with the same columns.

## Parameters

### formula

`string`

Formula string

### data

`any`[]

Data array (or Arquero-like table)

### options?

Additional options

#### intercept?

`boolean`

Add an "(Intercept)" column
  (never when the formula removes the intercept with '0 +' or '- 1')

#### modelIntercept?

`boolean`

Whether the model has an
  intercept, for coding factors, when the fitter adds the column itself
  (`intercept: false`); defaults to `intercept`

#### naOmit?

`boolean`

Drop incomplete rows (alias: omit_missing)

#### naVariables?

`string`[]

Further columns that must be
  complete for a row to be kept (e.g. a weights column)

#### random?

`boolean`

Use the random-effect terms

#### response?

`boolean`

Extract the response; false builds
  the predictor side only (e.g. for prediction on new data)

#### xlevels?

\{ \}

Factor levels from a
  previous call (a fit); a level not among them is an error, as in R

## Returns

`any`

{X, y, groups, randomEffects, columnNames, xlevels,
  intercept, parsed, rows, rowIndices, omitted}; `intercept` tells whether
  the model has an intercept
