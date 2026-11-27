---
title: "momentumStep"
---

> **momentumStep**(`x`, `gradient`, `state?`, `options?`): `object`

Defined in: [steps.js:49](https://github.com/tangent-to/opt/blob/ef719b00d73e8bbdb84b44ca84887d5158edf2e8/src/steps.js#L49)

Gradient descent with momentum: `v = μ v + lr · g; x -= v`.

## Parameters

### x

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

moved in place

### gradient

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

### state?

#### velocity

`Float64Array`

### options?

`StepOptions` & `object` = `{}`

## Returns

`object`

### velocity

> **velocity**: `Float64Array`
