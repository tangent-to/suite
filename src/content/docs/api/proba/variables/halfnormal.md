---
title: "halfnormal"
---

> `const` **halfnormal**: [`Distribution`](../interfaces/Distribution.md)\<\{ `sigma`: `number`; \}, \{ `dsigma`: `number`; `dx`: `number`; \}\>

Defined in: [halfnormal.js:37](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/halfnormal.js#L37)

Half-normal distribution: |Z| with Z ~ Normal(0, `sigma`), `sigma` > 0 the
standard deviation of Z.

Support: [0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

## Example

```ts
halfnormal.mean({ sigma: 1 }); // 0.7978845608028654, sigma * sqrt(2/pi)
```
