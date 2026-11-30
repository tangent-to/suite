---
title: "lgamma"
---

> `const` **lgamma**: (`aIn`, ...`rest`) => [`Var`](../classes/Var.md)

Defined in: [ops.js:568](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L568)

Elementwise log-gamma, `ln|Γ(x)|`, with the digamma function as its
derivative. What a Gamma or Beta log-density needs when its shape
parameter is itself being differentiated, as in a hierarchical prior.

## Parameters

### aIn

`any`

### rest

...`any`[]

## Returns

[`Var`](../classes/Var.md)
