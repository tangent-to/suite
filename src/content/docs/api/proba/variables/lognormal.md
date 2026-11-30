---
title: "lognormal"
---

> `const` **lognormal**: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>

Defined in: [lognormal.js:39](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/lognormal.js#L39)

Log-normal distribution: ln X ~ Normal(`mu`, `sigma`), so `mu` and
`sigma` > 0 are the mean and standard deviation of ln X, not of X.

Support: (0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

## Example

```ts
lognormal.mean({ mu: 0, sigma: 1 }); // 1.6487212707001282, exp(mu + sigma^2/2)
```
