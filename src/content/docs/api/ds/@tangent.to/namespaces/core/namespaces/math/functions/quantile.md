---
title: "quantile"
---

> **quantile**(`arr`, `p`, `options?`): `number` \| `number`[]

Defined in: [core/math.js:208](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/math.js#L208)

Compute the quantile(s) of an array

## Parameters

### arr

`number`[]

Array of numbers

### p

`number` \| `number`[]

Probability in [0, 1], or an array of probabilities

### options?

Options

#### method?

`string`

Interpolation method ('linear' or nearest)

#### naOmit?

`boolean`

Omit non-finite values instead of throwing

## Returns

`number` \| `number`[]

Quantile value, or array of quantiles if p is an array
