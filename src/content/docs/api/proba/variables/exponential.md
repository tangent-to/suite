---
title: "exponential"
---

> `const` **exponential**: [`Distribution`](../interfaces/Distribution.md)\<\{ `lambda`: `number`; \}, \{ `dlambda`: `number`; `dx`: `number`; \}\>

Defined in: [exponential.js:32](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/exponential.js#L32)

Exponential distribution with rate `lambda` > 0 (mean 1/lambda; not the
scale).

Support: [0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

## Example

```ts
exponential.cdf(1, { lambda: 2 }); // 0.8646647167633873
```
