---
title: "uniform"
---

> `const` **uniform**: `object`

Defined in: [stats/distribution.js:69](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/distribution.js#L69)

Uniform distribution's `pdf`, `cdf` and `quantile`, with parameters `{ min = 0, max = 1 }`; computed by
`@tangent.to/proba`.

## Type Declaration

### cdf

> **cdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### max?

`number`

###### min?

`number`

#### Returns

`number`

### pdf

> **pdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### max?

`number`

###### min?

`number`

#### Returns

`number`

### quantile

> **quantile**: (`p`, `params?`) => `number`

#### Parameters

##### p

`number`

##### params?

###### max?

`number`

###### min?

`number`

#### Returns

`number`
