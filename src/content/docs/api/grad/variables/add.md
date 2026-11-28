---
title: "add"
---

> `const` **add**: (...`args`) => `any`

Defined in: [ops.js:258](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L258)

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
