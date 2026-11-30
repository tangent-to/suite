---
title: "createOptimizer"
---

> **createOptimizer**(`name`, `options?`): [`GradientDescent`](../classes/GradientDescent.md) \| [`MomentumOptimizer`](../classes/MomentumOptimizer.md) \| [`RMSProp`](../classes/RMSProp.md) \| [`AdamOptimizer`](../classes/AdamOptimizer.md)

Defined in: [compat.js:228](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L228)

Create a `tangent/ds`-style optimizer by name.

## Parameters

### name

`"gd"` \| `"gradient_descent"` \| `"sgd"` \| `"momentum"` \| `"rmsprop"` \| `"adam"`

Case-insensitive;
  `'gd'`, `'gradient_descent'` and `'sgd'` all give a `GradientDescent`

### options?

`any` = `{}`

The class's constructor options

## Returns

[`GradientDescent`](../classes/GradientDescent.md) \| [`MomentumOptimizer`](../classes/MomentumOptimizer.md) \| [`RMSProp`](../classes/RMSProp.md) \| [`AdamOptimizer`](../classes/AdamOptimizer.md)

## Throws

for an unknown name

## Example

```ts
const opt = createOptimizer('adam', { learningRate: 0.1 });
opt.minimize((x) => ({ loss: x[0] ** 2, gradient: [2 * x[0]] }), [3]).x; // ≈ [0]
```
