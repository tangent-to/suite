---
title: "transpose"
---

> **transpose**(`aIn`, `perm?`): [`Var`](../classes/Var.md)

Defined in: [ops.js:1082](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L1082)

Permute axes. With no permutation the axes reverse, which for a matrix is
the transpose; `transpose(x, [0, 2, 1])` swaps the last two axes of a
batch, the `Kᵀ` in attention's `Q · Kᵀ`. The adjoint applies the inverse
permutation, adding into the parent in place.

## Parameters

### aIn

[`Var`](../classes/Var.md) \| `number`[][]

### perm?

`number`[]

a permutation of `0 … rank − 1`; reversed by default

## Returns

[`Var`](../classes/Var.md)
