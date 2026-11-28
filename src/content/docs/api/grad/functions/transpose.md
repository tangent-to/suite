---
title: "transpose"
---

> **transpose**(`aIn`, `perm?`): `Var`

Defined in: [ops.js:837](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L837)

Permute axes. With no permutation the axes reverse, which for a matrix is
the transpose; `transpose(x, [0, 2, 1])` swaps the last two axes of a
batch, the `Kᵀ` in attention's `Q · Kᵀ`. The adjoint applies the inverse
permutation, adding into the parent in place.

## Parameters

### aIn

`any`

### perm?

`number`[]

a permutation of `0 … rank − 1`; reversed by default

## Returns

`Var`
