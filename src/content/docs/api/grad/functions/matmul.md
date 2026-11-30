---
title: "matmul"
---

> **matmul**(`aIn`, `bIn`): [`Var`](../classes/Var.md)

Defined in: [ops.js:788](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L788)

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

[`Var`](../classes/Var.md) \| `number`[][]

(…, m, k)

### bIn

[`Var`](../classes/Var.md) \| `number`[] \| `number`[][]

(k, n), (k) or (…, k, n)

## Returns

[`Var`](../classes/Var.md)

(…, m, n), or (…, m) for a vector on the right
