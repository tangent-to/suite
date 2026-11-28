---
title: "concat"
---

> **concat**(`parts`, `options?`): `Var`

Defined in: [ops.js:1021](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L1021)

Join parts end to end. Scalars and vectors become one vector. Tensors of
rank 2 or more join along `axis`, agreeing on every other axis: for
matrices 0 stacks rows and 1 puts them side by side, which is how a
network joins the outputs of two branches for every row of a batch; axis
1 of `[n, 1, H]` states is how a recurrent network stacks its steps back
into `[n, T, H]`. The adjoint hands each part its slice.

## Parameters

### parts

`any`[]

### options?

for rank 2 and above; 0 by default

#### axis?

`number`

## Returns

`Var`
