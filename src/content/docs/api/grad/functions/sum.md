---
title: "sum"
---

> **sum**(`aIn`, `options?`): `Var`

Defined in: [ops.js:581](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L581)

Sum every element to a scalar, or sum along one axis.

With `{ axis }` the axis is removed: a `[n, d]` matrix summed over axis 1
gives one total per row, `[n]`. `keepDims: true` leaves it in place at
length 1 instead, `[n, 1]`, which broadcasts straight back against the
matrix it came from — what a softmax or a per-row normalization needs.

## Parameters

### aIn

`any`

### options?

#### axis?

`number`

#### keepDims?

`boolean`

## Returns

`Var`

## Example

```ts
const rowTotals = sum(X, { axis: 1, keepDims: true }); // [n, 1]
```
