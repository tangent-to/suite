---
title: "PolynomialFeatures"
---

Defined in: [ml/preprocessing.js:632](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L632)

Generate polynomial and interaction features

## Constructors

### Constructor

> **new PolynomialFeatures**(`__namedParameters?`): `PolynomialFeatures`

Defined in: [ml/preprocessing.js:633](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L633)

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

Defined in: [ml/preprocessing.js:638](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L638)

***

### \_tableColumns

> **\_tableColumns**: `any`

Defined in: [ml/preprocessing.js:639](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L639)

***

### \_tableNaOmit

> **\_tableNaOmit**: `boolean`

Defined in: [ml/preprocessing.js:640](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L640)

***

### degree

> **degree**: `number`

Defined in: [ml/preprocessing.js:634](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L634)

***

### includeBias

> **includeBias**: `boolean`

Defined in: [ml/preprocessing.js:635](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L635)

***

### nInputFeatures

> **nInputFeatures**: `any`

Defined in: [ml/preprocessing.js:636](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L636)

***

### nOutputFeatures

> **nOutputFeatures**: `number`

Defined in: [ml/preprocessing.js:637](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L637)

## Methods

### \_appendDegreePatterns()

> **\_appendDegreePatterns**(`degree`): `void`

Defined in: [ml/preprocessing.js:685](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L685)

#### Parameters

##### degree

`any`

#### Returns

`void`

***

### \_buildFeatureNames()

> **\_buildFeatureNames**(`columns?`): `string`[]

Defined in: [ml/preprocessing.js:712](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L712)

#### Parameters

##### columns?

`any` = `null`

#### Returns

`string`[]

***

### \_buildFeaturePatterns()

> **\_buildFeaturePatterns**(): `void`

Defined in: [ml/preprocessing.js:668](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L668)

#### Returns

`void`

***

### \_evaluatePattern()

> **\_evaluatePattern**(`pattern`, `row`): `any`

Defined in: [ml/preprocessing.js:704](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L704)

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

Defined in: [ml/preprocessing.js:643](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L643)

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

Defined in: [ml/preprocessing.js:739](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L739)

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

Defined in: [ml/preprocessing.js:813](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L813)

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

Defined in: [ml/preprocessing.js:765](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L765)

Transform to polynomial features

#### Parameters

##### X

`number`[][]

Feature matrix

#### Returns

`number`[][]

Polynomial features
