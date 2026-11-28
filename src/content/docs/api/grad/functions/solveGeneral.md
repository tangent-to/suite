---
title: "solveGeneral"
---

> **solveGeneral**(`aIn`, `bIn`): [`Var`](../classes/Var.md)

Defined in: [linalg.js:208](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/linalg.js#L208)

Solve A X = B for a GENERAL square A, via LU.

`solvePSD` covers the symmetric positive-definite case more cheaply, but a
structural equation model's Σ(θ) = F(I−A)⁻¹ S (I−A)⁻ᵀ Fᵀ has to invert
I−A, which is a matrix of directed paths and is not symmetric. Hence this.

The adjoint follows from X = A⁻¹B, so dX = −A⁻¹ dA X + A⁻¹ dB:

    B̄ = A⁻ᵀ X̄,     Ā = −B̄ Xᵀ

## Parameters

### aIn

[`Var`](../classes/Var.md) \| `number`[][]

square matrix (n × n)

### bIn

[`Var`](../classes/Var.md) \| `number`[] \| `number`[][]

(n × k) or (n)

## Returns

[`Var`](../classes/Var.md)

solution, shaped like `b`
