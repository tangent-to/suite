---
title: "SumKernel"
---

Defined in: [ml/kernels/sum.js:10](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/sum.js#L10)

Sum of kernels, such as `RBF` + `WhiteKernel` (learned noise) or `Matern` +
`DotProduct` (trend).

## Example

```ts
new SumKernel({ kernels: [new RBF(1, 1), new WhiteKernel(0.1)] })
```

## Extends

- [`Kernel`](Kernel.md)

## Constructors

### Constructor

> **new SumKernel**(`opts?`): `SumKernel`

Defined in: [ml/kernels/sum.js:15](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/sum.js#L15)

#### Parameters

##### opts?

###### kernels

[`Kernel`](Kernel.md)[]

Kernel instances, at least one

#### Returns

`SumKernel`

#### Overrides

[`Kernel`](Kernel.md).[`constructor`](Kernel.md#constructor)

## Properties

### kernels

> **kernels**: [`Kernel`](Kernel.md)[]

Defined in: [ml/kernels/sum.js:26](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/sum.js#L26)

## Methods

### call()

> **call**(`X1`, `X2?`): [`Matrix`](../../core/namespaces/linalg/classes/Matrix.md)

Defined in: [ml/kernels/sum.js:44](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/sum.js#L44)

The summed covariance matrix, `K(X1, X1)` when `X2` is omitted.

#### Parameters

##### X1

`number`[][]

##### X2?

`number`[][] = `null`

#### Returns

[`Matrix`](../../core/namespaces/linalg/classes/Matrix.md)

#### Overrides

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

Defined in: [ml/kernels/sum.js:29](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/sum.js#L29)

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

> **getParams**(): `object`

Defined in: [ml/kernels/sum.js:58](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/sum.js#L58)

#### Returns

`object`

##### kernels

> **kernels**: `object`[]

#### Overrides

[`Kernel`](Kernel.md).[`getParams`](Kernel.md#getparams)

***

### setParams()

> **setParams**(`params`): `void`

Defined in: [ml/kernels/sum.js:68](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/sum.js#L68)

Throws if given `kernels`: the children cannot be replaced.

#### Parameters

##### params

`any`

#### Returns

`void`

#### Overrides

[`Kernel`](Kernel.md).[`setParams`](Kernel.md#setparams)
