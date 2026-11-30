---
title: "RBF"
---

Defined in: [ml/kernels/rbf.js:11](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L11)

Radial basis function (squared exponential) kernel for
`GaussianProcessRegressor`: `variance * exp(-||x1 - x2||² / (2 lengthScale²))`.

## Example

```ts
new RBF(1.0, 1.0)                               // lengthScale, variance
new RBF({ lengthScale: [1, 2], variance: 0.5 }) // one length scale per input (ARD)
```

## Extends

- [`Kernel`](Kernel.md)

## Constructors

### Constructor

> **new RBF**(`lengthScaleOrOpts?`, `variance?`): `RBF`

Defined in: [ml/kernels/rbf.js:19](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L19)

#### Parameters

##### lengthScaleOrOpts?

`number` \| `number`[] \| \{ `amplitude?`: `number`; `blocks?`: `number`[]; `lengthScale?`: `number` \| `number`[]; `lengthScaleBounds?`: `number`[]; `variance?`: `number`; `varianceBounds?`: `number`[]; \}

Length scale (an array: one
  per input dimension), or options: `amplitude` is `variance`, `blocks` as in `Matern`, bounds `[low, high]`
  for `optimize`

##### variance?

`number` = `1.0`

Signal variance

#### Returns

`RBF`

#### Overrides

[`Kernel`](Kernel.md).[`constructor`](Kernel.md#constructor)

## Properties

### blocks

> **blocks**: `number`[]

Defined in: [ml/kernels/rbf.js:31](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L31)

***

### lengthScale

> **lengthScale**: `any`

Defined in: [ml/kernels/rbf.js:28](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L28)

***

### lengthScaleBounds

> **lengthScaleBounds**: `number`[]

Defined in: [ml/kernels/rbf.js:32](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L32)

***

### variance

> **variance**: `number`

Defined in: [ml/kernels/rbf.js:29](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L29)

***

### varianceBounds

> **varianceBounds**: `number`[]

Defined in: [ml/kernels/rbf.js:33](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L33)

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

Defined in: [ml/kernels/rbf.js:42](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L42)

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

Defined in: [ml/kernels/rbf.js:57](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L57)

#### Returns

`any`

#### Overrides

[`Kernel`](Kernel.md).[`getParams`](Kernel.md#getparams)

***

### setParams()

> **setParams**(`params`): `void`

Defined in: [ml/kernels/rbf.js:66](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/rbf.js#L66)

#### Parameters

##### params

###### amplitude?

`number`

###### lengthScale?

`number` \| `number`[]

###### variance?

`number`

#### Returns

`void`

#### Overrides

[`Kernel`](Kernel.md).[`setParams`](Kernel.md#setparams)
