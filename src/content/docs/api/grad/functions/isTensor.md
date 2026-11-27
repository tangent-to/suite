---
title: "isTensor"
---

> **isTensor**(`x`): `boolean`

Defined in: [tensor.js:89](https://github.com/tangent-to/grad/blob/8b4e481ae5f070374365cc7d58eb647f6c413bca/src/tensor.js#L89)

Is this already a tensor, `{ data: Float64Array, shape }`? The form a caller
may use for a parameter when it wants its gradient back as the same thing,
with no conversion to nested arrays on either side.

## Parameters

### x

`any`

## Returns

`boolean`
