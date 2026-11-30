---
title: "AdamOptimizer"
---

Defined in: [compat.js:177](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L177)

Adam as a `tangent/ds`-style optimizer object: `minimize(lossFn, x0)` returns `{x, history}`.

New code can call `adam` or `minimize` directly.

## Extends

- `Optimizer`

## Constructors

### Constructor

> **new AdamOptimizer**(`options?`): `AdamOptimizer`

Defined in: [compat.js:188](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L188)

#### Parameters

##### options?

###### beta1?

`number`

First-moment decay

###### beta2?

`number`

Second-moment decay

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

`AdamOptimizer`

#### Overrides

`Optimizer.constructor`

## Properties

### beta1

> **beta1**: `number`

Defined in: [compat.js:190](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L190)

***

### beta2

> **beta2**: `number`

Defined in: [compat.js:191](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L191)

***

### epsilon

> **epsilon**: `number`

Defined in: [compat.js:192](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L192)

***

### learningRate

> **learningRate**: `number`

Defined in: [compat.js:24](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L24)

#### Inherited from

[`GradientDescent`](GradientDescent.md).[`learningRate`](GradientDescent.md#learningrate)

***

### maxIter

> **maxIter**: `number`

Defined in: [compat.js:25](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L25)

#### Inherited from

[`GradientDescent`](GradientDescent.md).[`maxIter`](GradientDescent.md#maxiter)

***

### tol

> **tol**: `number`

Defined in: [compat.js:26](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L26)

#### Inherited from

[`GradientDescent`](GradientDescent.md).[`tol`](GradientDescent.md#tol)

***

### verbose

> **verbose**: `boolean`

Defined in: [compat.js:27](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L27)

#### Inherited from

[`GradientDescent`](GradientDescent.md).[`verbose`](GradientDescent.md#verbose)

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

Defined in: [compat.js:205](https://github.com/tangent-to/opt/blob/1788b5d2cca6ebeb0c2902a2a5c18e109e914bc1/src/compat.js#L205)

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
