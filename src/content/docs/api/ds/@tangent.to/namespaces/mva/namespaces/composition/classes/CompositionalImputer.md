---
title: "CompositionalImputer"
---

Defined in: [mva/composition.js:571](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L571)

Fit/transform wrapper around [imputeMissing](../functions/imputeMissing.md) for leakage-free
cross-validation. `fit()` learns the CLR mean of a training composition
(zeros and missing cells treated alike as left-censored); `transform()`
completes each row of new data toward that learned mean, holding the observed
parts fixed. Because every incomplete row is completed individually (toward a
shared target mean), below-detection samples do NOT collapse onto one constant
coordinate - the property that motivates lrEM imputation in the first place - 
while test rows never influence the imputation model.

## Example

```ts
const imp = new CompositionalImputer().fit(trainComp);
const trainZ = imp.transform(trainComp); // completed training rows
const testZ  = imp.transform(testComp);  // completed with train-only stats
```

## Constructors

### Constructor

> **new CompositionalImputer**(`opts?`): `CompositionalImputer`

Defined in: [mva/composition.js:577](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L577)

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

Defined in: [mva/composition.js:605](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L605)

***

### fitted

> **fitted**: `boolean`

Defined in: [mva/composition.js:580](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L580)

***

### maxIter

> **maxIter**: `number`

Defined in: [mva/composition.js:578](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L578)

***

### meanClr

> **meanClr**: `any`[]

Defined in: [mva/composition.js:604](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L604)

***

### tol

> **tol**: `number`

Defined in: [mva/composition.js:579](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L579)

## Methods

### fit()

> **fit**(`mat`): `CompositionalImputer`

Defined in: [mva/composition.js:593](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L593)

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

Defined in: [mva/composition.js:647](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L647)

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

Defined in: [mva/composition.js:615](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L615)

Complete each row of `mat` toward the learned CLR mean.

#### Parameters

##### mat

`number`[][]

Composition with zeros/missing.

#### Returns

`number`[][]

Strictly-positive completed composition.
