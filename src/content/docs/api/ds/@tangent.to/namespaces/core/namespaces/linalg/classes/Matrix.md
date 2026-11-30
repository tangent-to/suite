---
title: "Matrix"
---

Defined in: [core/matrix.js:27](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L27)

Dense matrix over nested row arrays (`m.data`), with the subset of
ml-matrix's API that ds uses; `add`, `sub`, `mul` and `div` change it in
place. `to2DArray()` gives plain arrays.

## Constructors

### Constructor

> **new Matrix**(`rowsOrData`, `columns?`): `Matrix`

Defined in: [core/matrix.js:33](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L33)

#### Parameters

##### rowsOrData

`number` \| `number`[][] \| `Matrix`

Row count,
  nested array, or Matrix to copy

##### columns?

`number`

Column count when rowsOrData is a number

#### Returns

`Matrix`

## Properties

### data

> **data**: `any`

Defined in: [core/matrix.js:35](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L35)

## Accessors

### columns

#### Get Signature

> **get** **columns**(): `any`

Defined in: [core/matrix.js:80](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L80)

##### Returns

`any`

***

### rows

#### Get Signature

> **get** **rows**(): `any`

Defined in: [core/matrix.js:76](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L76)

##### Returns

`any`

## Methods

### \_elementWise()

> **\_elementWise**(`other`, `op`): `Matrix`

Defined in: [core/matrix.js:152](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L152)

#### Parameters

##### other

`any`

##### op

`any`

#### Returns

`Matrix`

***

### add()

> **add**(`other`): `Matrix`

Defined in: [core/matrix.js:167](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L167)

#### Parameters

##### other

`any`

#### Returns

`Matrix`

***

### clone()

> **clone**(): `Matrix`

Defined in: [core/matrix.js:119](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L119)

#### Returns

`Matrix`

***

### div()

> **div**(`other`): `Matrix`

Defined in: [core/matrix.js:179](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L179)

#### Parameters

##### other

`any`

#### Returns

`Matrix`

***

### get()

> **get**(`i`, `j`): `any`

Defined in: [core/matrix.js:84](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L84)

#### Parameters

##### i

`any`

##### j

`any`

#### Returns

`any`

***

### getColumn()

> **getColumn**(`j`): `any`

Defined in: [core/matrix.js:97](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L97)

#### Parameters

##### j

`any`

#### Returns

`any`

***

### getRow()

> **getRow**(`i`): `any`

Defined in: [core/matrix.js:93](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L93)

#### Parameters

##### i

`any`

#### Returns

`any`

***

### max()

> **max**(): `number`

Defined in: [core/matrix.js:206](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L206)

#### Returns

`number`

***

### mean()

> **mean**(`by?`): `number` \| `number`[]

Defined in: [core/matrix.js:188](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L188)

Mean of all entries, or per-row/per-column means.

#### Parameters

##### by?

`"column"` \| `"row"`

Aggregation axis

#### Returns

`number` \| `number`[]

Grand mean, or one mean per row/column

***

### min()

> **min**(): `number`

Defined in: [core/matrix.js:214](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L214)

#### Returns

`number`

***

### mmul()

> **mmul**(`other`): `Matrix`

Defined in: [core/matrix.js:128](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L128)

Matrix product; returns a new Matrix.

#### Parameters

##### other

`number`[][] \| `Matrix`

Right operand

#### Returns

`Matrix`

this * other

***

### mul()

> **mul**(`other`): `Matrix`

Defined in: [core/matrix.js:175](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L175)

#### Parameters

##### other

`any`

#### Returns

`Matrix`

***

### set()

> **set**(`i`, `j`, `value`): `Matrix`

Defined in: [core/matrix.js:88](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L88)

#### Parameters

##### i

`any`

##### j

`any`

##### value

`any`

#### Returns

`Matrix`

***

### setColumn()

> **setColumn**(`j`, `values`): `Matrix`

Defined in: [core/matrix.js:106](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L106)

#### Parameters

##### j

`any`

##### values

`any`

#### Returns

`Matrix`

***

### setRow()

> **setRow**(`i`, `values`): `Matrix`

Defined in: [core/matrix.js:101](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L101)

#### Parameters

##### i

`any`

##### values

`any`

#### Returns

`Matrix`

***

### sub()

> **sub**(`other`): `Matrix`

Defined in: [core/matrix.js:171](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L171)

#### Parameters

##### other

`any`

#### Returns

`Matrix`

***

### subMatrix()

> **subMatrix**(`startRow`, `endRow`, `startColumn`, `endColumn`): `Matrix`

Defined in: [core/matrix.js:144](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L144)

#### Parameters

##### startRow

`any`

##### endRow

`any`

##### startColumn

`any`

##### endColumn

`any`

#### Returns

`Matrix`

***

### to1DArray()

> **to1DArray**(): `any`

Defined in: [core/matrix.js:115](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L115)

#### Returns

`any`

***

### to2DArray()

> **to2DArray**(): `any`

Defined in: [core/matrix.js:111](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L111)

#### Returns

`any`

***

### transpose()

> **transpose**(): `Matrix`

Defined in: [core/matrix.js:134](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L134)

#### Returns

`Matrix`

***

### columnVector()

> `static` **columnVector**(`values`): `Matrix`

Defined in: [core/matrix.js:68](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L68)

#### Parameters

##### values

`any`

#### Returns

`Matrix`

***

### diag()

> `static` **diag**(`values`): `Matrix`

Defined in: [core/matrix.js:61](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L61)

#### Parameters

##### values

`any`

#### Returns

`Matrix`

***

### eye()

> `static` **eye**(`rows`, `columns?`): `Matrix`

Defined in: [core/matrix.js:55](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L55)

#### Parameters

##### rows

`any`

##### columns?

`any` = `rows`

#### Returns

`Matrix`

***

### ones()

> `static` **ones**(`rows`, `columns`): `Matrix`

Defined in: [core/matrix.js:49](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L49)

#### Parameters

##### rows

`any`

##### columns

`any`

#### Returns

`Matrix`

***

### rowVector()

> `static` **rowVector**(`values`): `Matrix`

Defined in: [core/matrix.js:72](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L72)

#### Parameters

##### values

`any`

#### Returns

`Matrix`

***

### zeros()

> `static` **zeros**(`rows`, `columns`): `Matrix`

Defined in: [core/matrix.js:45](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/matrix.js#L45)

#### Parameters

##### rows

`any`

##### columns

`any`

#### Returns

`Matrix`
