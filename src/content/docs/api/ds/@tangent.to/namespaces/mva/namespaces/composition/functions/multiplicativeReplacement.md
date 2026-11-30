---
title: "multiplicativeReplacement"
---

> **multiplicativeReplacement**(`mat`, `delta?`): `any`[] \| `any`[][]

Defined in: [mva/composition.js:130](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L130)

Multiplicative replacement of zeros (Martín-Fernández, Barceló-Vidal &
Pawlowsky-Glahn, 2003).

Rows are closed to sum to 1; a zero part becomes `δ_j`, the non-zero parts
are multiplied by `1 − Σ δ_k` over the zeros, so their ratios are kept. A
row without zeros is only closed.

## Parameters

### mat

`any`[] \| `any`[][]

Compositional data: non-negative, every
  row with a positive total. Rows need not be closed.

### delta?

`number` \| `number`[]

Threshold for the zeros, as a
  proportion of the row total: one number, or one per part.

## Returns

`any`[] \| `any`[][]

Closed composition with no zeros, in the shape
  of the input (vector or matrix).

## Throws

On a negative value, a zero row total, a bad `delta`, or a
  row whose zeros' thresholds sum to 1 or more.
