---
title: "minimum"
---

> `const` **minimum**: (`aIn`, `bIn`, ...`rest`) => [`Var`](../classes/Var.md)

Defined in: [ops.js:495](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L495)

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
