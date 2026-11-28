---
title: "OneHotEncoder"
---

Defined in: [ml/preprocessing.js:464](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L464)

Encode categorical features as one-hot numeric array

## Constructors

### Constructor

> **new OneHotEncoder**(): `OneHotEncoder`

Defined in: [ml/preprocessing.js:465](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L465)

#### Returns

`OneHotEncoder`

## Properties

### \_tableColumns

> **\_tableColumns**: `any`

Defined in: [ml/preprocessing.js:468](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L468)

***

### categories

> **categories**: `any`[]

Defined in: [ml/preprocessing.js:466](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L466)

***

### nFeatures

> **nFeatures**: `any`

Defined in: [ml/preprocessing.js:467](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L467)

## Methods

### \_prepareInput()

> **\_prepareInput**(`X`, `__namedParameters?`): \{ `columns`: `any`; `matrix`: `any`[]; `rows`: `any`; \} \| \{ `columns`: `any`[]; `matrix`: `any`[][]; `rows`: `any`[]; \}

Defined in: [ml/preprocessing.js:471](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L471)

#### Parameters

##### X

`any`

##### \_\_namedParameters?

###### fallbackColumns?

`any` = `null`

###### requireColumnsMessage?

`string` = `'OneHotEncoder: columns are required when using table data'`

#### Returns

\{ `columns`: `any`; `matrix`: `any`[]; `rows`: `any`; \} \| \{ `columns`: `any`[]; `matrix`: `any`[][]; `rows`: `any`[]; \}

***

### fit()

> **fit**(`X`): `OneHotEncoder`

Defined in: [ml/preprocessing.js:505](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L505)

Fit encoder by discovering categories

#### Parameters

##### X

`any`

Categorical features matrix or {data, columns}

#### Returns

`OneHotEncoder`

this

***

### fitTransform()

> **fitTransform**(`X`): `number`[][]

Defined in: [ml/preprocessing.js:602](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L602)

Fit and transform in one step

#### Parameters

##### X

`any`[][]

Categorical features

#### Returns

`number`[][]

One-hot encoded features

***

### getFeatureNames()

> **getFeatureNames**(): `string`[]

Defined in: [ml/preprocessing.js:610](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L610)

Get feature names after one-hot encoding

#### Returns

`string`[]

Feature names

***

### transform()

> **transform**(`X`): `number`[][]

Defined in: [ml/preprocessing.js:529](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/ml/preprocessing.js#L529)

Transform to one-hot encoding

#### Parameters

##### X

`any`[][]

Categorical features

#### Returns

`number`[][]

One-hot encoded features
