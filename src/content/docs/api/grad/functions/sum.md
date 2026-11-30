---
title: "sum"
---

> **sum**(`aIn`, `options?`): [`Var`](../classes/Var.md)

Defined in: [ops.js:703](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L703)

Sum every element to a scalar, or sum along one axis.

With `{ axis }` the axis is removed: a `[n, d]` matrix summed over axis 1
gives one total per row, `[n]`. `keepDims: true` leaves it in place at
length 1 instead, `[n, 1]`, which broadcasts straight back against the
matrix it came from — what a softmax or a per-row normalization needs.

## Parameters

### aIn

[`Var`](../classes/Var.md) \| `number`[] \| `number`[][]

### options?

#### axis?

`number`

#### keepDims?

`boolean`

## Returns

[`Var`](../classes/Var.md)

## Example

```ts
const rowTotals = sum(X, { axis: 1, keepDims: true }); // [n, 1]
```
