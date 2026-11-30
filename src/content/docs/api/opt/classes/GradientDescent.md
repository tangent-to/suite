---
title: "GradientDescent"
---

Defined in: [compat.js:56](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L56)

Batch gradient descent, with optional backtracking line search, as a `tangent/ds`-style optimizer object: `minimize(lossFn, x0)` returns `{x, history}`.

New code can call `gradientDescent` or `minimize` directly.

## Extends

- `Optimizer`

## Constructors

### Constructor

> **new GradientDescent**(`options?`): `GradientDescent`

Defined in: [compat.js:67](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L67)

#### Parameters

##### options?

###### batchSize?

`number`

Stored, unused

###### learningRate?

`number`

Step size

###### lineSearch?

`boolean`

Backtracking line search in place of the fixed step

###### maxIter?

`number`

Maximum iterations

###### stochastic?

`boolean`

Stored, unused

###### tol?

`number`

Convergence tolerance on the gradient norm

###### verbose?

`boolean`

Log progress every 100 iterations

#### Returns

`GradientDescent`

#### Overrides

`Optimizer.constructor`

## Properties

### batchSize

> **batchSize**: `number`

Defined in: [compat.js:70](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L70)

***

### learningRate

> **learningRate**: `number`

Defined in: [compat.js:24](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L24)

#### Inherited from

`Optimizer.learningRate`

***

### lineSearch

> **lineSearch**: `boolean`

Defined in: [compat.js:71](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L71)

***

### maxIter

> **maxIter**: `number`

Defined in: [compat.js:25](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L25)

#### Inherited from

`Optimizer.maxIter`

***

### stochastic

> **stochastic**: `boolean`

Defined in: [compat.js:69](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L69)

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

Defined in: [compat.js:84](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L84)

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

###### history.learningRate

> **learningRate**: `number`[]

###### history.loss

> **loss**: `number`[]

##### x

> **x**: `number`[]

#### Overrides

`Optimizer.minimize`
