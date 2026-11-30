---
title: "MomentumOptimizer"
---

Defined in: [compat.js:98](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L98)

Gradient descent with momentum as a `tangent/ds`-style optimizer object: `minimize(lossFn, x0)` returns `{x, history}`.

New code can call `momentumDescent` or `minimize` directly.

## Extends

- `Optimizer`

## Constructors

### Constructor

> **new MomentumOptimizer**(`options?`): `MomentumOptimizer`

Defined in: [compat.js:107](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L107)

#### Parameters

##### options?

###### learningRate?

`number`

Step size

###### maxIter?

`number`

Maximum iterations

###### momentum?

`number`

Momentum coefficient

###### tol?

`number`

Convergence tolerance on the gradient norm

###### verbose?

`boolean`

Log progress every 100 iterations

#### Returns

`MomentumOptimizer`

#### Overrides

`Optimizer.constructor`

## Properties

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

### momentum

> **momentum**: `number`

Defined in: [compat.js:109](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L109)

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

Defined in: [compat.js:122](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L122)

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
