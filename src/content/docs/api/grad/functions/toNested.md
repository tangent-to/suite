---
title: "toNested"
---

> **toNested**(`t`): `number` \| `number`[] \| `number`[][]

Defined in: [tensor.js:262](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tensor.js#L262)

Convert a tensor back to the boundary currency: a number for rank 0, a flat
array for rank 1, nested rows for rank 2, and arrays nested one level per
axis beyond that.

## Parameters

### t

`Tensor`

## Returns

`number` \| `number`[] \| `number`[][]
