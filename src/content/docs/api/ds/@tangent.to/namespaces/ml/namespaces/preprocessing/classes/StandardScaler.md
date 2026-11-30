---
title: "StandardScaler"
---

Defined in: [ml/preprocessing.js:44](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L44)

Standardize features by removing mean and scaling to unit variance

## Constructors

### Constructor

> **new StandardScaler**(): `StandardScaler`

Defined in: [ml/preprocessing.js:45](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L45)

#### Returns

`StandardScaler`

## Properties

### \_tableColumns

> **\_tableColumns**: `any`[]

Defined in: [ml/preprocessing.js:49](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L49)

***

### \_tableNaOmit

> **\_tableNaOmit**: `boolean`

Defined in: [ml/preprocessing.js:50](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L50)

***

### means

> **means**: `any`[]

Defined in: [ml/preprocessing.js:46](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L46)

***

### nFeatures

> **nFeatures**: `any`

Defined in: [ml/preprocessing.js:48](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L48)

***

### stds

> **stds**: `any`[]

Defined in: [ml/preprocessing.js:47](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L47)

## Methods

### fit()

> **fit**(`X`): `StandardScaler`

Defined in: [ml/preprocessing.js:58](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L58)

Compute mean and standard deviation

#### Parameters

##### X

`any`

Feature matrix or {data, columns}

#### Returns

`StandardScaler`

this

***

### fitTransform()

> **fitTransform**(`X`): `number`[][]

Defined in: [ml/preprocessing.js:148](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L148)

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

Defined in: [ml/preprocessing.js:157](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L157)

Inverse transform (unscale)

#### Parameters

##### X

`number`[][]

Scaled features

#### Returns

`number`[][]

Original scale features

***

### toJSON()

> **toJSON**(): `object`

Defined in: [ml/preprocessing.js:171](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L171)

Serialize the scaling statistics and optional table feature order.

#### Returns

`object`

##### \_\_class\_\_

> **\_\_class\_\_**: `string` = `'StandardScaler'`

##### columns

> **columns**: `any`[]

##### means

> **means**: `any`[]

##### naOmit

> **naOmit**: `boolean`

##### stds

> **stds**: `any`[]

***

### transform()

> **transform**(`X`): `any`

Defined in: [ml/preprocessing.js:89](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L89)

Standardize features

#### Parameters

##### X

`any`

Feature matrix or {data, columns}

#### Returns

`any`

Scaled features or {data, columns, X}

***

### fromJSON()

> `static` **fromJSON**(`state`): `StandardScaler`

Defined in: [ml/preprocessing.js:183](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L183)

Restore a fitted scaler from JSON.

#### Parameters

##### state

`any`

#### Returns

`StandardScaler`
