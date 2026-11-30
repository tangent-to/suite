---
title: "studentT"
---

> `const` **studentT**: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `nu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dnu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>

Defined in: [studentt.js:50](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/studentt.js#L50)

Student's t distribution with `nu` > 0 degrees of freedom, location `mu` and
scale `sigma` > 0 (not the standard deviation).

Support: the real line. The mean is NaN for nu <= 1; the variance, sigma^2
nu/(nu-2), is Infinity for 1 < nu <= 2 and NaN for nu <= 1. A
`Distribution`: logpdf, pdf, cdf, quantile, dlogpdf, logDensity, sample,
sampleN, mean, variance, support, validate.

## Example

```ts
studentT.quantile(0.975, { nu: 10, mu: 0, sigma: 1 }); // 2.228138851986275
```
