---
title: "minimum"
---

> `const` **minimum**: (`aIn`, `bIn`, ...`rest`) => [`Var`](../classes/Var.md)

Defined in: [ops.js:358](https://github.com/tangent-to/grad/blob/8b4e481ae5f070374365cc7d58eb647f6c413bca/src/ops.js#L358)

Elementwise minimum, broadcasting a scalar against anything.

Mirrors [maximum](maximum.md): at a tie the whole adjoint goes to the LEFT operand,
so `minimum(x, 0)` at `x = 0` reports `dx = 1`. A NaN operand propagates.

## Parameters

### aIn

`any`

### bIn

`any`

### rest

...`any`[]

## Returns

[`Var`](../classes/Var.md)
