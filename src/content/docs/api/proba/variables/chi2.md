---
title: "chi2"
---

> `const` **chi2**: [`Distribution`](../interfaces/Distribution.md)\<\{ `k`: `number`; \}, \{ `dk`: `number`; `dx`: `number`; \}\>

Defined in: [chi2.js:49](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/chi2.js#L49)

Chi-squared distribution with `k` > 0 degrees of freedom (not necessarily an
integer).

Support: (0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

## Example

```ts
chi2.quantile(0.95, { k: 3 }); // 7.814727903251177
```
