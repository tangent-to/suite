---
title: "matmul"
---

> **matmul**(`aIn`, `bIn`): `Var`

Defined in: [ops.js:663](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L663)

Matrix product over the last two axes, as in numpy.

- `[m, k] · [k, n]` is the matrix product; a vector `[k]` on the right is
  a column and gives `[m]`.
- `[..., m, k] · [k, n]` applies one matrix to every leading index: a
  weight matrix against a batch of sequences `[n, T, F] · [F, H]`. Storage
  is row-major, so this is one `(… · m) × k` product, not a loop.
- `[..., m, k] · [..., k, n]` with the same leading axes multiplies block
  by block: attention's `Q · Kᵀ` per sequence.

## Parameters

### aIn

`any`

(…, m, k)

### bIn

`any`

(k, n), (k) or (…, k, n)

## Returns

`Var`

(…, m, n), or (…, m) for a vector on the right
