---
title: "relu"
---

> `const` **relu**: (`a`) => [`Var`](../classes/Var.md)

Defined in: [ops.js:580](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L580)

`max(a, 0)`, elementwise. `relu'(0) = 0`; a `NaN` stays `NaN`.

## Parameters

### a

`Operand`

## Returns

[`Var`](../classes/Var.md)
