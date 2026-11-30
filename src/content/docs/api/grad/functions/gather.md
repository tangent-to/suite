---
title: "gather"
---

> **gather**(`tableIn`, `indexIn`): [`Var`](../classes/Var.md)

Defined in: [ops.js:1377](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L1377)

Pick entries along the first axis of a table by index:
`out[i] = table[index[i]]`. The result has the index's shape followed by
the rest of the table's, so a `[V, D]` embedding table gathered at `[n, T]`
token ids gives `[n, T, D]`, and a `[K]` vector of group effects gathered
at `[n]` group labels gives `[n]` — a hierarchical model's `z[site]`.

The index is not differentiated. It may be a constant, or an input leaf
that changes between calls (a mini-batch of token ids); it is read and
checked on every forward pass. The adjoint scatter-adds back into the
table, so an entry picked twice receives both contributions.

## Parameters

### tableIn

[`Var`](../classes/Var.md) \| `number`[] \| `number`[][]

rank 1 or more

### indexIn

`number` \| [`Var`](../classes/Var.md) \| `number`[] \| `number`[][]

integers in [0, rows)

## Returns

[`Var`](../classes/Var.md)

## Example

```ts
const mu = add(alpha, gather(siteEffect, siteOfEachRow));
```
