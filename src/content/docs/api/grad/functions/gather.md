---
title: "gather"
---

> **gather**(`tableIn`, `indexIn`): `Var`

Defined in: [ops.js:1128](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L1128)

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

`any`

rank 1 or more

### indexIn

`any`

integers in [0, rows)

## Returns

`Var`

## Example

```ts
const mu = add(alpha, gather(siteEffect, siteOfEachRow));
```
