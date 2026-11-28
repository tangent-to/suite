---
title: "max"
---

> **max**(`aIn`, `options?`): `Var`

Defined in: [ops.js:615](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L615)

Largest element as a scalar, or the largest along one axis. Options as on
[sum](sum.md).

The adjoint goes to the position that won. At a tie that is the FIRST
position along the axis, the same left-wins convention as
[maximum](../variables/maximum.md). A NaN wins outright and propagates, so a sampler outside
a support still sees it.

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
// A stable log-sum-exp per row of logits Z: [n, d] → [n, 1]
const m = max(Z, { axis: 1, keepDims: true });
const lse = add(m, log(sum(exp(sub(Z, m)), { axis: 1, keepDims: true })));
```
