---
title: "LabelEncoder"
---

Defined in: [ml/preprocessing.js:352](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L352)

Encode target labels with value between 0 and n_classes-1

Classes are sorted as scikit-learn's `classes_`: numbers by value, strings
in code-point order (missing values, if any, last). Distinct from the
internal core/table.js LabelEncoder used by prepareX/prepareXY (persisted
with fitted models, same order); this one supports table descriptors.

## Constructors

### Constructor

> **new LabelEncoder**(): `LabelEncoder`

Defined in: [ml/preprocessing.js:353](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L353)

#### Returns

`LabelEncoder`

## Properties

### \_tableColumn

> **\_tableColumn**: `any`

Defined in: [ml/preprocessing.js:356](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L356)

***

### classes

> **classes**: `any`[]

Defined in: [ml/preprocessing.js:354](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L354)

***

### classMap

> **classMap**: `Map`\<`any`, `number`\>

Defined in: [ml/preprocessing.js:355](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L355)

## Methods

### \_extractLabelVector()

> **\_extractLabelVector**(`input`, `__namedParameters?`): `object`

Defined in: [ml/preprocessing.js:359](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L359)

#### Parameters

##### input

`any`

##### \_\_namedParameters?

###### fallbackColumn?

`any` = `null`

###### forTransform?

`boolean` = `false`

#### Returns

`object`

##### column

> **column**: `any`

##### rows

> **rows**: `any`[]

##### values

> **values**: `any`[]

***

### fit()

> **fit**(`y`): `LabelEncoder`

Defined in: [ml/preprocessing.js:386](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L386)

Fit label encoder

#### Parameters

##### y

`any`[]

Target labels

#### Returns

`LabelEncoder`

this

***

### fitTransform()

> **fitTransform**(`y`): `number`[]

Defined in: [ml/preprocessing.js:438](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L438)

Fit and transform in one step

#### Parameters

##### y

`any`[]

Target labels

#### Returns

`number`[]

Encoded labels

***

### inverseTransform()

> **inverseTransform**(`y`): `any`[]

Defined in: [ml/preprocessing.js:447](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L447)

Transform indices back to original labels

#### Parameters

##### y

`number`[]

Encoded labels

#### Returns

`any`[]

Original labels

***

### transform()

> **transform**(`y`): `number`[]

Defined in: [ml/preprocessing.js:400](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/preprocessing.js#L400)

Transform labels to indices

#### Parameters

##### y

`any`[]

Target labels

#### Returns

`number`[]

Encoded labels
