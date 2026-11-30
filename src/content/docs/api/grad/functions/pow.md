---
title: "pow"
---

> **pow**(`aIn`, `k`): [`Var`](../classes/Var.md)

Defined in: [ops.js:598](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L598)

Raise elementwise to a CONSTANT power. The exponent is not differentiated —
for a variable exponent write `exp(mul(k, log(x)))`, which carries both
partials and makes the domain restriction on `x` explicit.

## Parameters

### aIn

`number` \| [`Var`](../classes/Var.md) \| `number`[] \| `number`[][]

### k

`number`

## Returns

[`Var`](../classes/Var.md)
