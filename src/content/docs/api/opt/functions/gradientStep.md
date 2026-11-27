---
title: "gradientStep"
---

> **gradientStep**(`x`, `gradient`, `_state?`, `options?`): `null`

Defined in: [steps.js:34](https://github.com/tangent-to/opt/blob/ef719b00d73e8bbdb84b44ca84887d5158edf2e8/src/steps.js#L34)

Plain gradient descent: `x -= lr · g`. Stateless; returns `null` so it has
the signature of the others.

## Parameters

### x

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

moved in place

### gradient

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

### \_state?

`null` = `null`

### options?

`StepOptions` = `{}`

## Returns

`null`
