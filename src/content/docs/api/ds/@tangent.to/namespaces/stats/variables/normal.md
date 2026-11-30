---
title: "normal"
---

> `const` **normal**: `object`

Defined in: [stats/distribution.js:25](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/distribution.js#L25)

Normal distribution's `pdf`, `cdf` and `quantile`, with parameters `{ mean = 0, sd = 1 }`; computed by
`@tangent.to/proba`.

## Type Declaration

### cdf

> **cdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### mean?

`number`

###### sd?

`number`

#### Returns

`number`

### pdf

> **pdf**: (`x`, `params?`) => `number`

#### Parameters

##### x

`number`

##### params?

###### mean?

`number`

###### sd?

`number`

#### Returns

`number`

### quantile

> **quantile**: (`p`, `params?`) => `number`

#### Parameters

##### p

`number`

##### params?

###### mean?

`number`

###### sd?

`number`

#### Returns

`number`

## Example

```ts
stats.normal.quantile(0.975); // 1.959963984540054
```
