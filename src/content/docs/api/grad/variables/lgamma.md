---
title: "lgamma"
---

> `const` **lgamma**: (`aIn`, ...`rest`) => [`Var`](../classes/Var.md)

Defined in: [ops.js:459](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L459)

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
