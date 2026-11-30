---
title: "add"
---

> `const` **add**: (...`operands`) => [`Var`](../classes/Var.md)

Defined in: [ops.js:285](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/ops.js#L285)

Sum of two or more operands, elementwise, broadcasting a scalar against
anything and a vector against the rows of a matrix.

## Parameters

### operands

...`Operand`[]

## Returns

[`Var`](../classes/Var.md)

## Example

```ts
const mu = add(intercept, mul(slope, X), seasonOffset);
```
