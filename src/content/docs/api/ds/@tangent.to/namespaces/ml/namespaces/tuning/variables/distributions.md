---
title: "distributions"
---

> `const` **distributions**: `object`

Defined in: [ml/tuning.js:382](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/tuning.js#L382)

Parameter distributions for `RandomSearchCV`: `uniform(low, high)`,
`loguniform(low, high)`, `randint(low, high)` (an integer, `high` excluded)
and `choice(options)`.

## Type Declaration

### choice

> **choice**: (`options`) => `any`

#### Parameters

##### options

`any`[]

#### Returns

`any`

### loguniform

> **loguniform**: (`low`, `high`) => `any`

#### Parameters

##### low

`number`

##### high

`number`

#### Returns

`any`

### randint

> **randint**: (`low`, `high`) => `any`

#### Parameters

##### low

`number`

##### high

`number`

#### Returns

`any`

### uniform

> **uniform**: (`low`, `high`) => `any`

#### Parameters

##### low

`number`

##### high

`number`

#### Returns

`any`
