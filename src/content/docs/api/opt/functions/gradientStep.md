---
title: "gradientStep"
---

> **gradientStep**(`x`, `gradient`, `_state?`, `options?`): `null`

Defined in: [steps.js:35](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/steps.js#L35)

Take one plain gradient-descent step in place: `x -= lr · g`.

Stateless; returns `null` so it has the signature of the other steps,
`state = step(x, gradient, state, options)`.

## Parameters

### x

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

moved in place

### gradient

`ArrayLike`\<`number`\>

same length as x

### \_state?

`null` = `null`

unused

### options?

read on every call

#### learningRate?

`number`

Step size

## Returns

`null`
