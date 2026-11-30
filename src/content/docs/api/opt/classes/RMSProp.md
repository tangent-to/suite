---
title: "RMSProp"
---

Defined in: [compat.js:136](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L136)

RMSProp as a `tangent/ds`-style optimizer object: `minimize(lossFn, x0)` returns `{x, history}`.

New code can call `rmsprop` or `minimize` directly.

## Extends

- `Optimizer`

## Constructors

### Constructor

> **new RMSProp**(`options?`): `RMSProp`

Defined in: [compat.js:146](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L146)

#### Parameters

##### options?

###### decay?

`number`

Decay of the running mean of squared gradients

###### epsilon?

`number`

Added to the denominator

###### learningRate?

`number`

Step size

###### maxIter?

`number`

Maximum iterations

###### tol?

`number`

Convergence tolerance on the gradient norm

###### verbose?

`boolean`

Log progress every 100 iterations

#### Returns

`RMSProp`

#### Overrides

`Optimizer.constructor`

## Properties

### decay

> **decay**: `number`

Defined in: [compat.js:148](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L148)

***

### epsilon

> **epsilon**: `number`

Defined in: [compat.js:149](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L149)

***

### learningRate

> **learningRate**: `number`

Defined in: [compat.js:24](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L24)

#### Inherited from

`Optimizer.learningRate`

***

### maxIter

> **maxIter**: `number`

Defined in: [compat.js:25](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L25)

#### Inherited from

`Optimizer.maxIter`

***

### tol

> **tol**: `number`

Defined in: [compat.js:26](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L26)

#### Inherited from

`Optimizer.tol`

***

### verbose

> **verbose**: `boolean`

Defined in: [compat.js:27](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L27)

#### Inherited from

`Optimizer.verbose`

## Methods

### \_options()

> **\_options**(`options`): `object`

Defined in: [compat.js:41](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L41)

#### Parameters

##### options

`any`

#### Returns

`object`

##### learningRate

> **learningRate**: `number`

##### maxIter

> **maxIter**: `any`

##### tol

> **tol**: `any`

##### verbose

> **verbose**: `boolean`

#### Inherited from

`Optimizer._options`

***

### minimize()

> **minimize**(`lossFn`, `x0`, `options?`): `object`

Defined in: [compat.js:162](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L162)

Minimize `lossFn` from `x0`.

#### Parameters

##### lossFn

(`x`) => `number` \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `loss`: `number`; \} \| \{ `gradient`: `number`[] \| `Float64Array`\<`ArrayBufferLike`\>; `value`: `number`; \}

Objective; usually `{loss, gradient}`, finite differences for a number

##### x0

`number`[]

Initial parameters

##### options?

Overrides for this call

###### maxIter?

`number`

Maximum iterations

###### tol?

`number`

Gradient-norm tolerance

#### Returns

`object`

##### history

> **history**: `object`

###### history.gradNorm

> **gradNorm**: `number`[]

###### history.loss

> **loss**: `number`[]

##### x

> **x**: `number`[]

#### Overrides

`Optimizer.minimize`
