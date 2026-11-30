---
title: "LabelEncoder"
---

Defined in: [core/table.js:260](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L260)

Simple Label Encoder for categorical labels -> integers

Note: this is the internal encoder used by prepareX/prepareXY and
persisted with fitted models. Its classes are sorted as `sortedLabels`
(scikit-learn's `classes_`, R's factor levels), so class `k` is the k-th
label in that order. The user-facing ml.preprocessing.LabelEncoder is a
separate class (table-descriptor support).

handleUnknown controls what transform() does with categories not seen
during fit: 'error' (default) throws, 'ignore' maps them to NaN, and
'extend' registers them as new classes, after the fitted ones (legacy
behaviour; unsafe at predict time because indices grow past the fitted
class set).

## Constructors

### Constructor

> **new LabelEncoder**(`__namedParameters?`): `LabelEncoder`

Defined in: [core/table.js:261](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L261)

#### Parameters

##### \_\_namedParameters?

###### handleUnknown?

`string` = `'error'`

#### Returns

`LabelEncoder`

## Properties

### classes\_

> **classes\_**: `any`[]

Defined in: [core/table.js:262](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L262)

***

### classIndex

> **classIndex**: `Map`\<`any`, `any`\>

Defined in: [core/table.js:263](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L263)

***

### handleUnknown

> **handleUnknown**: `string`

Defined in: [core/table.js:264](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L264)

## Methods

### fit()

> **fit**(`values?`): `LabelEncoder`

Defined in: [core/table.js:267](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L267)

#### Parameters

##### values?

`any`[] = `[]`

#### Returns

`LabelEncoder`

***

### fitTransform()

> **fitTransform**(`values?`): `any`[]

Defined in: [core/table.js:293](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L293)

#### Parameters

##### values?

`any`[] = `[]`

#### Returns

`any`[]

***

### inverseTransform()

> **inverseTransform**(`indices?`): `any`[]

Defined in: [core/table.js:298](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L298)

#### Parameters

##### indices?

`any`[] = `[]`

#### Returns

`any`[]

***

### toJSON()

> **toJSON**(): `object`

Defined in: [core/table.js:302](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L302)

#### Returns

`object`

##### \_\_class\_\_

> **\_\_class\_\_**: `string` = `'LabelEncoder'`

##### classes

> **classes**: `any`[]

##### handleUnknown

> **handleUnknown**: `string`

***

### transform()

> **transform**(`values?`): `any`[]

Defined in: [core/table.js:273](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L273)

#### Parameters

##### values?

`any`[] = `[]`

#### Returns

`any`[]

***

### fromJSON()

> `static` **fromJSON**(`obj?`): `LabelEncoder`

Defined in: [core/table.js:310](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L310)

#### Parameters

##### obj?

#### Returns

`LabelEncoder`
