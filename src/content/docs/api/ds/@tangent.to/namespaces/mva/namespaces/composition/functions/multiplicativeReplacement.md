---
title: "multiplicativeReplacement"
---

> **multiplicativeReplacement**(`mat`, `delta?`): `any`[] \| `any`[][]

Defined in: [mva/composition.js:137](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L137)

Multiplicative replacement of zeros (Martín-Fernández, Barceló-Vidal &
Pawlowsky-Glahn, 2003).

Each row is first closed to sum to 1, so `delta` is a proportion of the row
total. For a closed row `x` and thresholds `δ_j`:

- `r_j = δ_j` where `x_j = 0`;
- `r_j = x_j · (1 − Σ_{k : x_k = 0} δ_k)` elsewhere.

Equivalently, on a row of total `c`, zeros become `δ_j · c` and the non-zero
parts are multiplied by `1 − Σ_{k : x_k = 0} δ_k`. The total does not change.
Non-zero parts are rescaled by a common factor, so their ratios are kept:
`r_i / r_j = x_i / x_j`. This is the subcompositional coherence that the
method exists for. A row with no zeros is only closed. The result is closed
(rows sum to 1).

Reference: Martín-Fernández, J. A., Barceló-Vidal, C. & Pawlowsky-Glahn, V.
(2003). Dealing with zeros and missing values in compositional data sets
using nonparametric imputation. *Mathematical Geology*, 35(3), 253–278.
https://doi.org/10.1023/A:1023866030544

## Parameters

### mat

`any`[] \| `any`[][]

Compositional data: non-negative, every
  row with a positive total. Rows need not be closed.

### delta?

`number` \| `number`[]

Threshold for the zeros, as a
  proportion of the row total. Pass one number for every part, or an array
  with one threshold per part (default: 1e-6).

## Returns

`any`[] \| `any`[][]

Closed composition with no zeros, in the shape
  of the input (vector or matrix).

## Throws

If `mat` has a negative value, if a row has a zero total,
  if `delta` is not positive or (as an array) does not have one entry per
  part, or if a row's thresholds for its zeros sum to 1 or more.
