---
title: "Distribution\<P, G\>"
---

Defined in: [index.js:42](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L42)

## Type Parameters

### P

`P`

### G

`G`

## Properties

### cdf

> **cdf**: (`x`, `params`) => `number`

Defined in: [index.js:51](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L51)

P(X <= x)

#### Parameters

##### x

`number`

##### params

`P`

#### Returns

`number`

***

### dlogpdf

> **dlogpdf**: (`x`, `params`) => `G`

Defined in: [index.js:54](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L54)

gradient of logpdf at x, inside the support:
  `dx` (continuous only) and `d` + each parameter

#### Parameters

##### x

`number`

##### params

`P`

#### Returns

`G`

***

### kind

> **kind**: `"continuous"` \| `"discrete"`

Defined in: [index.js:44](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L44)

***

### logDensity

> **logDensity**: (`x`, `params`) => `any`

Defined in: [index.js:56](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L56)

the log density as a
  `@tangent.to/grad` expression: `x` and the parameters may be numbers, arrays or `Var`s;
  returns a `Var`, elementwise (the broadcast shape of `x` and the parameters), without
  checking the support

#### Parameters

##### x

`any`

##### params

\{ \[K in string \| number \| symbol\]: any \}

#### Returns

`any`

***

### logpdf

> **logpdf**: (`x`, `params`) => `number`

Defined in: [index.js:48](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L48)

log density (log pmf if discrete);
  -Infinity outside the support

#### Parameters

##### x

`number`

##### params

`P`

#### Returns

`number`

***

### mean

> **mean**: (`params`) => `number`

Defined in: [index.js:62](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L62)

NaN where undefined

#### Parameters

##### params

`P`

#### Returns

`number`

***

### name

> **name**: `string`

Defined in: [index.js:43](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L43)

its export name, such as `'normal'`

***

### params

> **params**: `string`[]

Defined in: [index.js:45](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L45)

the parameter names, in order

***

### pdf

> **pdf**: (`x`, `params`) => `number`

Defined in: [index.js:50](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L50)

`exp(logpdf)` (the pmf if discrete)

#### Parameters

##### x

`number`

##### params

`P`

#### Returns

`number`

***

### quantile

> **quantile**: (`p`, `params`) => `number`

Defined in: [index.js:52](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L52)

inverse cdf, p in [0, 1];
  discrete: the smallest k with cdf(k) >= p

#### Parameters

##### p

`number`

##### params

`P`

#### Returns

`number`

***

### sample

> **sample**: (`params`, `rng`) => `number`

Defined in: [index.js:60](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L60)

one draw

#### Parameters

##### params

`P`

##### rng

[`Rng`](Rng.md)

#### Returns

`number`

***

### sampleN

> **sampleN**: (`params`, `rng`, `n`) => `number`[]

Defined in: [index.js:61](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L61)

n draws, as an Array

#### Parameters

##### params

`P`

##### rng

[`Rng`](Rng.md)

##### n

`number`

#### Returns

`number`[]

***

### support

> **support**: (`params`) => \[`number`, `number`\]

Defined in: [index.js:46](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L46)

`[min, max]`, the bounds of the support

#### Parameters

##### params

`P`

#### Returns

\[`number`, `number`\]

***

### validate

> **validate**: (`params`) => `void`

Defined in: [index.js:47](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L47)

throws an Error on invalid parameters

#### Parameters

##### params

`P`

#### Returns

`void`

***

### variance

> **variance**: (`params`) => `number`

Defined in: [index.js:63](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L63)

Infinity where it diverges, NaN where undefined

#### Parameters

##### params

`P`

#### Returns

`number`
