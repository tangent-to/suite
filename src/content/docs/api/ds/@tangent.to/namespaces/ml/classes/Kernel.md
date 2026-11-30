---
title: "Kernel"
---

Defined in: [ml/kernels/base.js:14](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/base.js#L14)

Base class of the Gaussian-process kernels: `call(X1, X2)` gives the
covariance matrix; subclasses implement `compute(x1, x2)`.

## Extended by

- [`RBF`](RBF.md)
- [`Periodic`](Periodic.md)
- [`RationalQuadratic`](RationalQuadratic.md)
- [`ConstantKernel`](ConstantKernel.md)
- [`SumKernel`](SumKernel.md)
- [`Matern`](Matern.md)
- [`DotProduct`](DotProduct.md)
- [`WhiteKernel`](WhiteKernel.md)

## Constructors

### Constructor

> **new Kernel**(): `Kernel`

#### Returns

`Kernel`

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

***

### clone()

> **clone**(): `Kernel`

Defined in: [ml/kernels/base.js:88](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/base.js#L88)

Clone the kernel with the same parameters

#### Returns

`Kernel`

New kernel instance

***

### compute()

> **compute**(`_x1`, `_x2`): `number`

Defined in: [ml/kernels/base.js:21](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/base.js#L21)

Compute covariance between two points

#### Parameters

##### \_x1

`any`

##### \_x2

`any`

#### Returns

`number`

Covariance value

***

### getParams()

> **getParams**(): `any`

Defined in: [ml/kernels/base.js:72](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/base.js#L72)

Get kernel hyperparameters

#### Returns

`any`

Hyperparameters

***

### setParams()

> **setParams**(`_params`): `void`

Defined in: [ml/kernels/base.js:80](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/base.js#L80)

Set kernel hyperparameters

#### Parameters

##### \_params

`any`

#### Returns

`void`
