---
title: "lgamma"
---

> `const` **lgamma**: (`aIn`, ...`rest`) => [`Var`](../classes/Var.md)

Defined in: [ops.js:430](https://github.com/tangent-to/grad/blob/8b4e481ae5f070374365cc7d58eb647f6c413bca/src/ops.js#L430)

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
