---
title: "gamma"
---

> `const` **gamma**: [`Distribution`](../interfaces/Distribution.md)\<\{ `alpha`: `number`; `beta`: `number`; \}, \{ `dalpha`: `number`; `dbeta`: `number`; `dx`: `number`; \}\>

Defined in: [gamma.js:73](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/gamma.js#L73)

Gamma distribution with shape `alpha` > 0 and rate `beta` > 0 (mean
alpha/beta; scipy's scale is 1/beta).

Support: (0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

## Example

```ts
gamma.quantile(0.95, { alpha: 2, beta: 0.5 }); // 9.487729036781156
```
