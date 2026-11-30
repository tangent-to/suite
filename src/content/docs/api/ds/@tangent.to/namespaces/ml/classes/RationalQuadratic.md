---
title: "RationalQuadratic"
---

Defined in: [ml/kernels/rational-quadratic.js:7](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rational-quadratic.js#L7)

Rational quadratic kernel, a mixture of RBF length scales:
`variance * (1 + ||x1 - x2||² / (2 alpha lengthScale²))^(-alpha)`; the RBF as alpha → ∞.

## Extends

- [`Kernel`](Kernel.md)

## Constructors

### Constructor

> **new RationalQuadratic**(`lengthScaleOrOpts?`, `alpha?`, `variance?`): `RationalQuadratic`

Defined in: [ml/kernels/rational-quadratic.js:14](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rational-quadratic.js#L14)

#### Parameters

##### lengthScaleOrOpts?

`number` \| \{ `alpha?`: `number`; `amplitude?`: `number`; `lengthScale?`: `number`; `variance?`: `number`; \}

Length scale, or options (`amplitude` is `variance`)

##### alpha?

`number` = `1.0`

Mixture parameter

##### variance?

`number` = `1.0`

Signal variance

#### Returns

`RationalQuadratic`

#### Overrides

[`Kernel`](Kernel.md).[`constructor`](Kernel.md#constructor)

## Properties

### alpha

> **alpha**: `number`

Defined in: [ml/kernels/rational-quadratic.js:25](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rational-quadratic.js#L25)

***

### lengthScale

> **lengthScale**: `number`

Defined in: [ml/kernels/rational-quadratic.js:24](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rational-quadratic.js#L24)

***

### variance

> **variance**: `number`

Defined in: [ml/kernels/rational-quadratic.js:26](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rational-quadratic.js#L26)

## Methods

### call()

> **call**(`X1`, `X2?`): `Matrix`

Defined in: [ml/kernels/base.js:31](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/base.js#L31)

Compute covariance matrix between sets of points

#### Parameters

##### X1

`any`

First set of points (n1 x d)

##### X2?

`any` = `null`

Second set of points (n2 x d). If omitted, computes K(X1, X1)

#### Returns

`Matrix`

Covariance matrix (n1 x n2)

#### Inherited from

[`Kernel`](Kernel.md).[`call`](Kernel.md#call)

***

### clone()

> **clone**(): [`Kernel`](Kernel.md)

Defined in: [ml/kernels/base.js:88](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/base.js#L88)

Clone the kernel with the same parameters

#### Returns

[`Kernel`](Kernel.md)

New kernel instance

#### Inherited from

[`Kernel`](Kernel.md).[`clone`](Kernel.md#clone)

***

### compute()

> **compute**(`x1`, `x2`): `number`

Defined in: [ml/kernels/rational-quadratic.js:34](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rational-quadratic.js#L34)

Compute covariance between two points

#### Parameters

##### x1

`any`

First point

##### x2

`any`

Second point

#### Returns

`number`

Covariance value

#### Overrides

[`Kernel`](Kernel.md).[`compute`](Kernel.md#compute)

***

### getParams()

> **getParams**(): `any`

Defined in: [ml/kernels/rational-quadratic.js:45](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rational-quadratic.js#L45)

#### Returns

`any`

#### Overrides

[`Kernel`](Kernel.md).[`getParams`](Kernel.md#getparams)

***

### setParams()

> **setParams**(`params`): `void`

Defined in: [ml/kernels/rational-quadratic.js:54](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rational-quadratic.js#L54)

#### Parameters

##### params

###### alpha?

`number`

###### amplitude?

`number`

###### lengthScale?

`number`

###### variance?

`number`

#### Returns

`void`

#### Overrides

[`Kernel`](Kernel.md).[`setParams`](Kernel.md#setparams)
