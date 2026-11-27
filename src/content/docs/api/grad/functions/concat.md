---
title: "concat"
---

> **concat**(`parts`, `options?`): `Var`

Defined in: [ops.js:788](https://github.com/tangent-to/grad/blob/8b4e481ae5f070374365cc7d58eb647f6c413bca/src/ops.js#L788)

Join parts end to end. Scalars and vectors become one vector. Matrices join
along `axis`: 0 stacks their rows (same column count), 1 puts them side by
side (same row count), which is how a network joins the outputs of two
branches for every row of a batch. The adjoint hands each part its slice.

## Parameters

### parts

`any`[]

### options?

for matrices; 0 by default

#### axis?

`number`

## Returns

`Var`
