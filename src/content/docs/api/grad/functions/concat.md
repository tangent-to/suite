---
title: "concat"
---

> **concat**(`parts`, `options?`): [`Var`](../classes/Var.md)

Defined in: [ops.js:1268](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L1268)

Join parts end to end. Scalars and vectors become one vector. Tensors of
rank 2 or more join along `axis`, agreeing on every other axis: for
matrices 0 stacks rows and 1 puts them side by side, which is how a
network joins the outputs of two branches for every row of a batch; axis
1 of `[n, 1, H]` states is how a recurrent network stacks its steps back
into `[n, T, H]`. The adjoint hands each part its slice.

## Parameters

### parts

(`number` \| [`Var`](../classes/Var.md) \| `number`[] \| `number`[][])[]

### options?

for rank 2 and above; 0 by default

#### axis?

`number`

## Returns

[`Var`](../classes/Var.md)
