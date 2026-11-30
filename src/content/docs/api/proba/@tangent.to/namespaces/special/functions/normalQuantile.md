---
title: "normalQuantile"
---

> **normalQuantile**(`p`): `number`

Defined in: [special.js:401](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/special.js#L401)

Inverse standard normal CDF (probit), Acklam's approximation refined
with one Halley step against erfc — accurate to full double precision.

## Parameters

### p

`number`

Probability in [0, 1]; 0 and 1 give -Infinity and Infinity

## Returns

`number`

z with Φ(z) = p
