---
title: "beta"
---

> `const` **beta**: `object`

Defined in: [stats/distribution.js:179](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/distribution.js#L179)

Beta distribution's `pdf`, `cdf` and `quantile`, with parameters `{ alpha = 1, beta = 1 }`; computed by
`@tangent.to/proba`.

## Type Declaration

### cdf

> **cdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### alpha?

`number`

###### beta?

`number`

#### Returns

`number`

### pdf

> **pdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### alpha?

`number`

###### beta?

`number`

#### Returns

`number`

### quantile

> **quantile**: (`p`, `params?`) => `number`

#### Parameters

##### p

`number`

##### params?

###### alpha?

`number`

###### beta?

`number`

#### Returns

`number`
