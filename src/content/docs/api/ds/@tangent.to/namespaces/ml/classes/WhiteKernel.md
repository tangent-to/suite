---
title: "WhiteKernel"
---

Defined in: [ml/kernels/white.js:18](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/white.js#L18)

White-noise kernel, `noiseLevel` on the diagonal of K(X, X) only: noise
estimated from the data (with `optimize: true`), where the regressor's
`alpha` is noise known and fixed, as scikit-learn's `WhiteKernel`.

Being in the kernel, the noise enters `predict(X, { returnStd: true })`:
the std is that of a new observation, not of the latent function.

## Example

```ts
new GaussianProcessRegressor({
  kernel: new SumKernel({ kernels: [new RBF(1.0, 1.0), new WhiteKernel(0.1)] }),
  optimize: true,
});
```

## Extends

- [`Kernel`](Kernel.md)

## Constructors

### Constructor

> **new WhiteKernel**(`noiseLevelOrOpts?`): `WhiteKernel`

Defined in: [ml/kernels/white.js:24](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/white.js#L24)

#### Parameters

##### noiseLevelOrOpts?

`number` \| \{ `noiseLevel?`: `number`; `noiseLevelBounds?`: `number`[]; \}

Noise variance, or
  options (aliases `noise_level`, `variance`, `noise_level_bounds`); `noiseLevelBounds` is `[low, high]` for
  `optimize`, a floor keeping many ARD length scales from driving the noise to zero

#### Returns

`WhiteKernel`

#### Overrides

[`Kernel`](Kernel.md).[`constructor`](Kernel.md#constructor)

## Properties

### noiseLevel

> **noiseLevel**: `any`

Defined in: [ml/kernels/white.js:28](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/white.js#L28)

***

### noiseLevelBounds

> **noiseLevelBounds**: `any`

Defined in: [ml/kernels/white.js:33](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/white.js#L33)

## Methods

### call()

> **call**(`X1`, `X2?`): [`Matrix`](../../core/namespaces/linalg/classes/Matrix.md)

Defined in: [ml/kernels/white.js:58](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/white.js#L58)

`noiseLevel · I` for K(X1, X1) (no `X2`), zeros for a cross-covariance.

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

Defined in: [ml/kernels/white.js:46](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/white.js#L46)

`noiseLevel` when `x1` and `x2` are the same array (the same observation), else 0.

#### Parameters

##### x1

`number`[]

##### x2

`number`[]

#### Returns

`number`

#### Overrides

[`Kernel`](Kernel.md).[`compute`](Kernel.md#compute)

***

### getParams()

> **getParams**(): `any`

Defined in: [ml/kernels/white.js:73](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/white.js#L73)

#### Returns

`any`

#### Overrides

[`Kernel`](Kernel.md).[`getParams`](Kernel.md#getparams)

***

### setParams()

> **setParams**(`params`): `void`

Defined in: [ml/kernels/white.js:80](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kernels/white.js#L80)

#### Parameters

##### params

###### noise_level?

`number`

###### noiseLevel?

`number`

###### variance?

`number`

#### Returns

`void`

#### Overrides

[`Kernel`](Kernel.md).[`setParams`](Kernel.md#setparams)
