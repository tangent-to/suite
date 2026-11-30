---
title: "max"
---

> **max**(`aIn`, `options?`): [`Var`](../classes/Var.md)

Defined in: [ops.js:737](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L737)

Largest element as a scalar, or the largest along one axis. Options as on
[sum](sum.md).

The adjoint goes to the position that won. At a tie that is the FIRST
position along the axis, the same left-wins convention as
[maximum](../variables/maximum.md). A NaN wins outright and propagates, so a sampler outside
a support still sees it.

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
// A stable log-sum-exp per row of logits Z: [n, d] → [n, 1]
const m = max(Z, { axis: 1, keepDims: true });
const lse = add(m, log(sum(exp(sub(Z, m)), { axis: 1, keepDims: true })));
```
