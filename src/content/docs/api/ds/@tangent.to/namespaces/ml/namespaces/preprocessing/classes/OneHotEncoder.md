---
title: "OneHotEncoder"
---

Defined in: [ml/preprocessing.js:466](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L466)

Encode categorical features as one-hot numeric array

## Constructors

### Constructor

> **new OneHotEncoder**(): `OneHotEncoder`

Defined in: [ml/preprocessing.js:467](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L467)

#### Returns

`OneHotEncoder`

## Properties

### \_tableColumns

> **\_tableColumns**: `any`

Defined in: [ml/preprocessing.js:470](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L470)

***

### categories

> **categories**: `any`[]

Defined in: [ml/preprocessing.js:468](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L468)

***

### nFeatures

> **nFeatures**: `any`

Defined in: [ml/preprocessing.js:469](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L469)

## Methods

### \_prepareInput()

> **\_prepareInput**(`X`, `__namedParameters?`): \{ `columns`: `any`; `matrix`: `any`[]; `rows`: `any`; \} \| \{ `columns`: `any`[]; `matrix`: `any`[][]; `rows`: `any`[]; \}

Defined in: [ml/preprocessing.js:473](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L473)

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

Defined in: [ml/preprocessing.js:507](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L507)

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

Defined in: [ml/preprocessing.js:604](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L604)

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

Defined in: [ml/preprocessing.js:612](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L612)

Get feature names after one-hot encoding

#### Returns

`string`[]

Feature names

***

### transform()

> **transform**(`X`): `number`[][]

Defined in: [ml/preprocessing.js:531](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L531)

Transform to one-hot encoding

#### Parameters

##### X

`any`[][]

Categorical features

#### Returns

`number`[][]

One-hot encoded features
