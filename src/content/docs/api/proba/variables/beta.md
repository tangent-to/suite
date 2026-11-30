---
title: "beta"
---

> `const` **beta**: [`Distribution`](../interfaces/Distribution.md)\<\{ `alpha`: `number`; `beta`: `number`; \}, \{ `dalpha`: `number`; `dbeta`: `number`; `dx`: `number`; \}\>

Defined in: [beta.js:49](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/beta.js#L49)

Beta distribution with shape parameters `alpha` > 0 and `beta` > 0 (mean
alpha/(alpha+beta)).

Support: (0, 1). A `Distribution`: logpdf, pdf, cdf, quantile, dlogpdf,
logDensity, sample, sampleN, mean, variance, support, validate.

## Example

```ts
beta.cdf(0.5, { alpha: 2, beta: 3 }); // 0.6875000000000007
```
