---
title: "PolynomialFeatures"
---

Defined in: [ml/preprocessing.js:630](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L630)

Generate polynomial and interaction features

## Constructors

### Constructor

> **new PolynomialFeatures**(`__namedParameters?`): `PolynomialFeatures`

Defined in: [ml/preprocessing.js:631](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L631)

#### Parameters

##### \_\_namedParameters?

###### degree?

`number` = `2`

###### includeBias?

`boolean` = `false`

#### Returns

`PolynomialFeatures`

## Properties

### \_featurePatterns

> **\_featurePatterns**: `any`[]

Defined in: [ml/preprocessing.js:636](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L636)

***

### \_tableColumns

> **\_tableColumns**: `any`

Defined in: [ml/preprocessing.js:637](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L637)

***

### \_tableNaOmit

> **\_tableNaOmit**: `boolean`

Defined in: [ml/preprocessing.js:638](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L638)

***

### degree

> **degree**: `number`

Defined in: [ml/preprocessing.js:632](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L632)

***

### includeBias

> **includeBias**: `boolean`

Defined in: [ml/preprocessing.js:633](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L633)

***

### nInputFeatures

> **nInputFeatures**: `any`

Defined in: [ml/preprocessing.js:634](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L634)

***

### nOutputFeatures

> **nOutputFeatures**: `number`

Defined in: [ml/preprocessing.js:635](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L635)

## Methods

### \_appendDegreePatterns()

> **\_appendDegreePatterns**(`degree`): `void`

Defined in: [ml/preprocessing.js:683](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L683)

#### Parameters

##### degree

`any`

#### Returns

`void`

***

### \_buildFeatureNames()

> **\_buildFeatureNames**(`columns?`): `string`[]

Defined in: [ml/preprocessing.js:710](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L710)

#### Parameters

##### columns?

`any` = `null`

#### Returns

`string`[]

***

### \_buildFeaturePatterns()

> **\_buildFeaturePatterns**(): `void`

Defined in: [ml/preprocessing.js:666](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L666)

#### Returns

`void`

***

### \_evaluatePattern()

> **\_evaluatePattern**(`pattern`, `row`): `any`

Defined in: [ml/preprocessing.js:702](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L702)

#### Parameters

##### pattern

`any`

##### row

`any`

#### Returns

`any`

***

### \_normalizeInput()

> **\_normalizeInput**(`X`, `__namedParameters?`): \{ `matrix`: `any`[][]; `tableInput`: \{ `naOmit`: `boolean`; `prepared`: \{ `columns`: `any`[]; `encoders`: \{ \}; `n`: `number`; `rows`: `any`[]; `sourceLength`: `number`; `validIndices`: `any`[]; `X`: `any`[][]; \}; \}; \} \| \{ `matrix`: `any`[]; `tableInput`: `any`; \}

Defined in: [ml/preprocessing.js:641](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L641)

#### Parameters

##### X

`any`

##### \_\_namedParameters?

###### fallbackColumns?

`any` = `null`

###### fallbackNaOmit?

`boolean` = `true`

###### requireColumnsMessage?

`string` = `'PolynomialFeatures: columns are required when using table data'`

#### Returns

\{ `matrix`: `any`[][]; `tableInput`: \{ `naOmit`: `boolean`; `prepared`: \{ `columns`: `any`[]; `encoders`: \{ \}; `n`: `number`; `rows`: `any`[]; `sourceLength`: `number`; `validIndices`: `any`[]; `X`: `any`[][]; \}; \}; \} \| \{ `matrix`: `any`[]; `tableInput`: `any`; \}

***

### fit()

> **fit**(`X`): `PolynomialFeatures`

Defined in: [ml/preprocessing.js:737](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L737)

Fit by determining input/output dimensions

#### Parameters

##### X

`number`[][]

Feature matrix

#### Returns

`PolynomialFeatures`

this

***

### fitTransform()

> **fitTransform**(`X`): `number`[][]

Defined in: [ml/preprocessing.js:811](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L811)

Fit and transform in one step

#### Parameters

##### X

`number`[][]

Feature matrix

#### Returns

`number`[][]

Polynomial features

***

### transform()

> **transform**(`X`): `number`[][]

Defined in: [ml/preprocessing.js:763](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L763)

Transform to polynomial features

#### Parameters

##### X

`number`[][]

Feature matrix

#### Returns

`number`[][]

Polynomial features
