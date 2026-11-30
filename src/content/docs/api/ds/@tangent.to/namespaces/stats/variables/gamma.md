---
title: "gamma"
---

> `const` **gamma**: `object`

Defined in: [stats/distribution.js:135](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/distribution.js#L135)

Gamma distribution's `pdf`, `cdf` and `quantile`, with parameters `{ shape = 1, scale = 1 }` or
`{ shape, rate }` (R's convention); computed by
`@tangent.to/proba`.

## Type Declaration

### cdf

> **cdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### rate?

`number`

###### scale?

`number`

###### shape?

`number`

#### Returns

`number`

### pdf

> **pdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### rate?

`number`

###### scale?

`number`

###### shape?

`number`

#### Returns

`number`

### quantile

> **quantile**: (`p`, `params?`) => `number`

#### Parameters

##### p

`number`

##### params?

###### rate?

`number`

###### scale?

`number`

###### shape?

`number`

#### Returns

`number`
