---
title: "pow"
---

> **pow**(`aIn`, `k`): `Var`

Defined in: [ops.js:482](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L482)

Raise elementwise to a CONSTANT power. The exponent is not differentiated —
for a variable exponent write `exp(mul(k, log(x)))`, which carries both
partials and makes the domain restriction on `x` explicit.

## Parameters

### aIn

`any`

### k

`number`

## Returns

`Var`
