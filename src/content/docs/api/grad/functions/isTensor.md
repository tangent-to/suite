---
title: "isTensor"
---

> **isTensor**(`x`): `boolean`

Defined in: [tensor.js:91](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tensor.js#L91)

Is this already a tensor, `{ data: Float64Array, shape }`? The form a caller
may use for a parameter when it wants its gradient back as the same thing,
with no conversion to nested arrays on either side.

## Parameters

### x

`any`

## Returns

`boolean`
