---
title: "CompositionalImputer"
---

Defined in: [mva/composition.js:557](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L557)

Fit/transform wrapper around [imputeMissing](../functions/imputeMissing.md), for leakage-free
cross-validation.

`fit()` learns the CLR mean of a training composition (zeros and missing
cells both treated as missing), `transform()` completes each row of new
data toward it, the observed parts kept.

## Example

```ts
const imp = new CompositionalImputer().fit(trainComp);
const testZ = imp.transform(testComp); // completed with train-only stats
```

## Constructors

### Constructor

> **new CompositionalImputer**(`opts?`): `CompositionalImputer`

Defined in: [mva/composition.js:563](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L563)

#### Parameters

##### opts?

###### maxIter?

`number` = `100`

EM iterations for the training fit.

###### tol?

`number` = `1e-9`

Convergence tolerance for the training fit.

#### Returns

`CompositionalImputer`

## Properties

### D

> **D**: `any`

Defined in: [mva/composition.js:591](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L591)

***

### fitted

> **fitted**: `boolean`

Defined in: [mva/composition.js:566](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L566)

***

### maxIter

> **maxIter**: `number`

Defined in: [mva/composition.js:564](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L564)

***

### meanClr

> **meanClr**: `any`[]

Defined in: [mva/composition.js:590](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L590)

***

### tol

> **tol**: `number`

Defined in: [mva/composition.js:565](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L565)

## Methods

### fit()

> **fit**(`mat`): `CompositionalImputer`

Defined in: [mva/composition.js:579](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L579)

Learn the CLR mean of the (imputed) training composition.

#### Parameters

##### mat

`number`[][]

Training composition with zeros/missing.

#### Returns

`CompositionalImputer`

this

***

### fitTransform()

> **fitTransform**(`mat`): `number`[][]

Defined in: [mva/composition.js:633](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L633)

Convenience: fit then transform the same matrix.

#### Parameters

##### mat

`number`[][]

Composition with zeros/missing values (n samples × D parts)

#### Returns

`number`[][]

Strictly-positive completed composition

***

### transform()

> **transform**(`mat`): `number`[][]

Defined in: [mva/composition.js:601](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L601)

Complete each row of `mat` toward the learned CLR mean.

#### Parameters

##### mat

`number`[][]

Composition with zeros/missing.

#### Returns

`number`[][]

Strictly-positive completed composition.
