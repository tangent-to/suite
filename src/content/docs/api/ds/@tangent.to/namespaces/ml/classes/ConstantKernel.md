---
title: "ConstantKernel"
---

Defined in: [ml/kernels/constant.js:8](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/constant.js#L8)

Constant kernel: the same covariance `value` for every pair of inputs, a
constant offset when added with `SumKernel` (there is no product kernel;
other kernels scale with their `variance`).

## Extends

- [`Kernel`](Kernel.md)

## Constructors

### Constructor

> **new ConstantKernel**(`valueOrOpts?`): `ConstantKernel`

Defined in: [ml/kernels/constant.js:12](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/constant.js#L12)

#### Parameters

##### valueOrOpts?

`number` \| \{ `amplitude?`: `number`; `value?`: `number`; \}

The constant (`amplitude` is an alias)

#### Returns

`ConstantKernel`

#### Overrides

[`Kernel`](Kernel.md).[`constructor`](Kernel.md#constructor)

## Properties

### value

> **value**: `number`

Defined in: [ml/kernels/constant.js:16](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/constant.js#L16)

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

> **compute**(): `number`

Defined in: [ml/kernels/constant.js:23](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/constant.js#L23)

#### Returns

`number`

#### Overrides

[`Kernel`](Kernel.md).[`compute`](Kernel.md#compute)

***

### getParams()

> **getParams**(): `any`

Defined in: [ml/kernels/constant.js:28](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/constant.js#L28)

#### Returns

`any`

#### Overrides

[`Kernel`](Kernel.md).[`getParams`](Kernel.md#getparams)

***

### setParams()

> **setParams**(`params`): `void`

Defined in: [ml/kernels/constant.js:33](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/constant.js#L33)

#### Parameters

##### params

###### amplitude?

`number`

###### value?

`number`

#### Returns

`void`

#### Overrides

[`Kernel`](Kernel.md).[`setParams`](Kernel.md#setparams)
