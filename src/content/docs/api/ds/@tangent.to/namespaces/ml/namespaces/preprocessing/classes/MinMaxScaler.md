---
title: "MinMaxScaler"
---

Defined in: [ml/preprocessing.js:208](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L208)

Scale features to a given range [min, max]

## Constructors

### Constructor

> **new MinMaxScaler**(`__namedParameters?`): `MinMaxScaler`

Defined in: [ml/preprocessing.js:209](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L209)

#### Parameters

##### \_\_namedParameters?

###### featureRange?

`number`[] = `...`

#### Returns

`MinMaxScaler`

## Properties

### \_tableColumns

> **\_tableColumns**: `any`[]

Defined in: [ml/preprocessing.js:214](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L214)

***

### \_tableNaOmit

> **\_tableNaOmit**: `boolean`

Defined in: [ml/preprocessing.js:215](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L215)

***

### dataMax

> **dataMax**: `any`[]

Defined in: [ml/preprocessing.js:212](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L212)

***

### dataMin

> **dataMin**: `any`[]

Defined in: [ml/preprocessing.js:211](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L211)

***

### featureRange

> **featureRange**: `number`[]

Defined in: [ml/preprocessing.js:210](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L210)

***

### nFeatures

> **nFeatures**: `number`

Defined in: [ml/preprocessing.js:213](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L213)

## Methods

### fit()

> **fit**(`X`): `MinMaxScaler`

Defined in: [ml/preprocessing.js:223](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L223)

Compute min and max for scaling

#### Parameters

##### X

`number`[][]

Feature matrix

#### Returns

`MinMaxScaler`

this

***

### fitTransform()

> **fitTransform**(`X`): `number`[][]

Defined in: [ml/preprocessing.js:315](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L315)

Fit and transform in one step

#### Parameters

##### X

`number`[][]

Feature matrix

#### Returns

`number`[][]

Scaled features

***

### inverseTransform()

> **inverseTransform**(`X`): `number`[][]

Defined in: [ml/preprocessing.js:324](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L324)

Inverse transform

#### Parameters

##### X

`number`[][]

Scaled features

#### Returns

`number`[][]

Original scale features

***

### transform()

> **transform**(`X`): `number`[][]

Defined in: [ml/preprocessing.js:255](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L255)

Scale features to range

#### Parameters

##### X

`number`[][]

Feature matrix

#### Returns

`number`[][]

Scaled features
