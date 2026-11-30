---
title: "normal"
---

> `const` **normal**: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>

Defined in: [normal.js:36](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/normal.js#L36)

Normal (Gaussian) distribution with mean `mu` and standard deviation
`sigma` > 0 (not the variance).

Support: the real line. A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

## Example

```ts
normal.cdf(1.96, { mu: 0, sigma: 1 }); // 0.9750021048517796
```
