---
title: "momentumStep"
---

> **momentumStep**(`x`, `gradient`, `state?`, `options?`): `object`

Defined in: [steps.js:53](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/steps.js#L53)

Take one gradient-descent-with-momentum step in place: `v = μ v + lr · g; x -= v`.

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

#### velocity

`Float64Array`

### options?

read on every call

#### learningRate?

`number`

Step size

#### momentum?

`number`

μ

## Returns

`object`

the state, to pass to the next call

### velocity

> **velocity**: `Float64Array`
