---
title: "poisson"
---

> `const` **poisson**: [`Distribution`](../interfaces/Distribution.md)\<\{ `lambda`: `number`; \}, \{ `dlambda`: `number`; \}\>

Defined in: [poisson.js:21](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/poisson.js#L21)

Poisson distribution with rate (and mean) `lambda` > 0.

Support: {0, 1, 2, ...}. Discrete: logpdf and pdf are the log pmf and pmf,
and dlogpdf has no dx. A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

## Example

```ts
poisson.cdf(2, { lambda: 3 }); // 0.4231900811268444
```
