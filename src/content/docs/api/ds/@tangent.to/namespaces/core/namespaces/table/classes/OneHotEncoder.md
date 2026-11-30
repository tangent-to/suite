---
title: "OneHotEncoder"
---

Defined in: [core/table.js:326](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L326)

Simple OneHotEncoder for a single categorical column
Note: this encoder returns an array of arrays (one-hot vectors)

## Constructors

### Constructor

> **new OneHotEncoder**(`__namedParameters?`): `OneHotEncoder`

Defined in: [core/table.js:327](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L327)

#### Parameters

##### \_\_namedParameters?

###### handleUnknown?

`string` = `'ignore'`

#### Returns

`OneHotEncoder`

## Properties

### \_columnConfigs

> **\_columnConfigs**: `Map`\<`any`, `any`\>

Defined in: [core/table.js:331](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L331)

***

### \_columns

> **\_columns**: `any`[]

Defined in: [core/table.js:395](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L395)

***

### \_encoders

> **\_encoders**: `Map`\<`any`, `any`\>

Defined in: [core/table.js:396](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L396)

***

### categories\_

> **categories\_**: `any`[]

Defined in: [core/table.js:328](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L328)

***

### catIndex

> **catIndex**: `Map`\<`any`, `any`\>

Defined in: [core/table.js:329](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L329)

***

### handleUnknown

> **handleUnknown**: `string`

Defined in: [core/table.js:330](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L330)

## Methods

### \_fitDeclarative()

> **\_fitDeclarative**(`options`): `OneHotEncoder`

Defined in: [core/table.js:386](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L386)

Declarative API for fit

#### Parameters

##### options

`any`

{ data, columns }

#### Returns

`OneHotEncoder`

this

***

### \_fitTransformDeclarative()

> **\_fitTransformDeclarative**(`options`): `any`[]

Defined in: [core/table.js:451](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L451)

Declarative API for fitTransform

#### Parameters

##### options

`any`

{ data, columns }

#### Returns

`any`[]

Array of objects with one-hot encoded columns

***

### \_transformDeclarative()

> **\_transformDeclarative**(`options`): `any`[]

Defined in: [core/table.js:418](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L418)

Declarative API for transform

#### Parameters

##### options

`any`

{ data }

#### Returns

`any`[]

Array of objects with one-hot encoded columns

***

### fit()

> **fit**(`values?`): `OneHotEncoder`

Defined in: [core/table.js:334](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L334)

#### Parameters

##### values?

`any`[] = `[]`

#### Returns

`OneHotEncoder`

***

### fitTransform()

> **fitTransform**(`valuesOrOptions?`): `any`[]

Defined in: [core/table.js:368](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L368)

#### Parameters

##### valuesOrOptions?

`any`[] = `[]`

#### Returns

`any`[]

***

### getFeatureNames()

> **getFeatureNames**(`prefix?`): `string`[]

Defined in: [core/table.js:460](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L460)

Get all feature names for declarative API

#### Parameters

##### prefix?

`string` = `''`

#### Returns

`string`[]

All feature names across all columns

***

### toJSON()

> **toJSON**(): `object`

Defined in: [core/table.js:477](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L477)

#### Returns

`object`

##### \_\_class\_\_

> **\_\_class\_\_**: `string` = `'OneHotEncoder'`

##### categories

> **categories**: `any`[]

***

### transform()

> **transform**(`values?`): `any`[][]

Defined in: [core/table.js:347](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L347)

#### Parameters

##### values?

`any`[] = `[]`

#### Returns

`any`[][]

***

### fromJSON()

> `static` **fromJSON**(`obj?`): `OneHotEncoder`

Defined in: [core/table.js:481](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L481)

#### Parameters

##### obj?

#### Returns

`OneHotEncoder`
