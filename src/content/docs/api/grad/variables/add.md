---
title: "add"
---

> `const` **add**: (...`args`) => `any`

Defined in: [ops.js:229](https://github.com/tangent-to/grad/blob/8b4e481ae5f070374365cc7d58eb647f6c413bca/src/ops.js#L229)

Sum of two or more operands, elementwise, broadcasting a scalar against
anything and a vector against the rows of a matrix.

## Parameters

### args

...`any`[]

## Returns

`any`

## Example

```ts
const mu = add(intercept, mul(slope, X), seasonOffset);
```
