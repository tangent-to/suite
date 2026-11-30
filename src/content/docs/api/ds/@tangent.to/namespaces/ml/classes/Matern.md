---
title: "Matern"
---

Defined in: [ml/kernels/matern.js:13](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L13)

Matérn kernel with smoothness `nu` of 0.5, 1.5, 2.5 or Infinity (the RBF),
as scikit-learn's `Matern`.

## Example

```ts
new Matern(1.0, 2.5)                                              // lengthScale, nu
new Matern({ lengthScale: [1, 1, 3], blocks: [0, 0, 1, 1, 2], nu: 1.5 }) // 5 inputs, 3 length scales
```

## Extends

- [`Kernel`](Kernel.md)

## Constructors

### Constructor

> **new Matern**(`lengthScaleOrOpts?`, `nu?`, `variance?`): `Matern`

Defined in: [ml/kernels/matern.js:27](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L27)

#### Parameters

##### lengthScaleOrOpts?

`any` = `1.0`

A length scale (an array: one per input dimension),
  or options

##### nu?

`number` = `1.5`

##### variance?

`number` = `1.0`

#### Returns

`Matern`

#### Overrides

[`Kernel`](Kernel.md).[`constructor`](Kernel.md#constructor)

## Properties

### blocks

> **blocks**: `any`

Defined in: [ml/kernels/matern.js:51](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L51)

***

### lengthScale

> **lengthScale**: `any`

Defined in: [ml/kernels/matern.js:43](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L43)

***

### lengthScaleBounds

> **lengthScaleBounds**: `any`

Defined in: [ml/kernels/matern.js:53](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L53)

***

### nu

> **nu**: `any`

Defined in: [ml/kernels/matern.js:44](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L44)

***

### variance

> **variance**: `any`

Defined in: [ml/kernels/matern.js:45](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L45)

***

### varianceBounds

> **varianceBounds**: `any`

Defined in: [ml/kernels/matern.js:54](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L54)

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

> **compute**(`x1`, `x2`): `any`

Defined in: [ml/kernels/matern.js:69](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L69)

Compute covariance between two points

#### Parameters

##### x1

`any`

First point

##### x2

`any`

Second point

#### Returns

`any`

Covariance value

#### Overrides

[`Kernel`](Kernel.md).[`compute`](Kernel.md#compute)

***

### getParams()

> **getParams**(): `any`

Defined in: [ml/kernels/matern.js:109](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L109)

#### Returns

`any`

#### Overrides

[`Kernel`](Kernel.md).[`getParams`](Kernel.md#getparams)

***

### setParams()

> **setParams**(`params`): `void`

Defined in: [ml/kernels/matern.js:118](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/matern.js#L118)

#### Parameters

##### params

###### amplitude?

`number`

###### lengthScale?

`number` \| `number`[]

###### nu?

`number`

###### variance?

`number`

#### Returns

`void`

#### Overrides

[`Kernel`](Kernel.md).[`setParams`](Kernel.md#setparams)
