---
title: "chisq"
---

> `const` **chisq**: `object`

Defined in: [stats/distribution.js:226](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/distribution.js#L226)

Chi-square distribution's `pdf`, `cdf` and `quantile`, with parameter `{ df = 1 }`; computed by
`@tangent.to/proba`.

## Type Declaration

### cdf

> **cdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### df?

`number`

#### Returns

`number`

### pdf

> **pdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### df?

`number`

#### Returns

`number`

### quantile

> **quantile**: (`p`, `params?`) => `number`

#### Parameters

##### p

`number`

##### params?

###### df?

`number`

#### Returns

`number`
