---
title: "DotProduct"
---

Defined in: [ml/kernels/dot-product.js:8](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/dot-product.js#L8)

Dot-product (linear) kernel, `sigma0² + x1 · x2`: added to a `Matern` or
`RBF` with `SumKernel`, it gives a global linear trend, as scikit-learn's
`DotProduct`.

## Extends

- [`Kernel`](Kernel.md)

## Constructors

### Constructor

> **new DotProduct**(`sigma0OrOpts?`): `DotProduct`

Defined in: [ml/kernels/dot-product.js:12](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/dot-product.js#L12)

#### Parameters

##### sigma0OrOpts?

`number` \| \{ `sigma_0?`: `number`; `sigma0?`: `number`; \}

Inhomogeneity `sigma0`, or `{ sigma0 }`

#### Returns

`DotProduct`

#### Overrides

[`Kernel`](Kernel.md).[`constructor`](Kernel.md#constructor)

## Properties

### sigma0

> **sigma0**: `number` \| \{ `sigma_0?`: `number`; `sigma0?`: `number`; \}

Defined in: [ml/kernels/dot-product.js:15](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/dot-product.js#L15)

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

Defined in: [ml/kernels/dot-product.js:21](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/dot-product.js#L21)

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

Defined in: [ml/kernels/dot-product.js:28](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/dot-product.js#L28)

#### Returns

`any`

#### Overrides

[`Kernel`](Kernel.md).[`getParams`](Kernel.md#getparams)

***

### setParams()

> **setParams**(`params?`): `void`

Defined in: [ml/kernels/dot-product.js:33](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/dot-product.js#L33)

#### Parameters

##### params?

###### sigma_0?

`number`

###### sigma0?

`number`

#### Returns

`void`

#### Overrides

[`Kernel`](Kernel.md).[`setParams`](Kernel.md#setparams)
