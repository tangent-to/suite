---
title: "adamStep"
---

> **adamStep**(`x`, `gradient`, `state?`, `options?`): `object`

Defined in: [steps.js:117](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/steps.js#L117)

Take one Adam step in place (Kingma and Ba, 2015): bias-corrected first and second moments.

Keep one state per parameter tensor. The step count lives in the state, so
bias correction is right however many tensors share one options object.

## Parameters

### x

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

moved in place

### gradient

`ArrayLike`\<`number`\>

same length as x

### state?

from
  the previous call; null to start

#### m

`Float64Array`

#### t

`number`

#### v

`Float64Array`

### options?

read on every call

#### beta1?

`number`

First-moment decay

#### beta2?

`number`

Second-moment decay

#### epsilon?

`number`

Added to the denominator

#### learningRate?

`number`

Step size

## Returns

`object`

the state, to
  pass to the next call

### m

> **m**: `Float64Array`

### t

> **t**: `number`

### v

> **v**: `Float64Array`

## Example

```ts
const x = [3, -2];
let state = null;
for (let i = 0; i < 500; i++) {
  state = adamStep(x, [2 * x[0], 2 * x[1]], state, { learningRate: 0.1 });
}
// x ≈ [0, 0]
```
