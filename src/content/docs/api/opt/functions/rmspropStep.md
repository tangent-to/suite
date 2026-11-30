---
title: "rmspropStep"
---

> **rmspropStep**(`x`, `gradient`, `state?`, `options?`): `object`

Defined in: [steps.js:78](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/steps.js#L78)

Take one RMSProp step in place: a running mean of squared gradients scales each coordinate's step.

## Parameters

### x

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

moved in place

### gradient

`ArrayLike`\<`number`\>

same length as x

### state?

from the previous call;
  null to start

#### cache

`Float64Array`

### options?

read on every call

#### decay?

`number`

Decay of the running mean

#### epsilon?

`number`

Added to the denominator

#### learningRate?

`number`

Step size

## Returns

`object`

the state, to pass to the next call

### cache

> **cache**: `Float64Array`
