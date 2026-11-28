---
title: "MinMaxScaler"
---

Defined in: [ml/preprocessing.js:207](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L207)

Scale features to a given range [min, max]

## Constructors

### Constructor

> **new MinMaxScaler**(`__namedParameters?`): `MinMaxScaler`

Defined in: [ml/preprocessing.js:208](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L208)

#### Parameters

##### \_\_namedParameters?

###### featureRange?

`number`[] = `...`

#### Returns

`MinMaxScaler`

## Properties

### \_tableColumns

> **\_tableColumns**: `any`[]

Defined in: [ml/preprocessing.js:213](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L213)

***

### \_tableNaOmit

> **\_tableNaOmit**: `boolean`

Defined in: [ml/preprocessing.js:214](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L214)

***

### dataMax

> **dataMax**: `any`[]

Defined in: [ml/preprocessing.js:211](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L211)

***

### dataMin

> **dataMin**: `any`[]

Defined in: [ml/preprocessing.js:210](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L210)

***

### featureRange

> **featureRange**: `number`[]

Defined in: [ml/preprocessing.js:209](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L209)

***

### nFeatures

> **nFeatures**: `number`

Defined in: [ml/preprocessing.js:212](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L212)

## Methods

### fit()

> **fit**(`X`): `MinMaxScaler`

Defined in: [ml/preprocessing.js:222](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L222)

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

Defined in: [ml/preprocessing.js:314](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L314)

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

Defined in: [ml/preprocessing.js:323](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L323)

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

Defined in: [ml/preprocessing.js:254](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L254)

Scale features to range

#### Parameters

##### X

`number`[][]

Feature matrix

#### Returns

`number`[][]

Scaled features
