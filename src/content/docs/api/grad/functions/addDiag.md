---
title: "addDiag"
---

> **addDiag**(`aIn`, `alphaIn`): [`Var`](../classes/Var.md)

Defined in: [ops.js:1144](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L1144)

Add a constant to the diagonal of a square matrix — the jitter/noise idiom
(`K + αI`) that every Gaussian-process likelihood opens with. Differentiable
in both the matrix and the scalar.

## Parameters

### aIn

[`Var`](../classes/Var.md) \| `number`[][]

square matrix

### alphaIn

`number` \| [`Var`](../classes/Var.md) \| `number`[]

scalar, or one variance per row

## Returns

[`Var`](../classes/Var.md)
