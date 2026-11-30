---
title: "binomial"
---

> `const` **binomial**: [`Distribution`](../interfaces/Distribution.md)\<\{ `n`: `number`; `p`: `number`; \}, \{ `dp`: `number`; \}\>

Defined in: [binomial.js:24](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/binomial.js#L24)

Binomial distribution: successes in `n` independent trials (`n` a
non-negative integer), each succeeding with probability `p` in [0, 1].

Support: {0, 1, ..., n}. Discrete: logpdf and pdf are the log pmf and pmf,
and dlogpdf gives only dp (no dx, no dn). A `Distribution`: logpdf, pdf,
cdf, quantile, dlogpdf, logDensity, sample, sampleN, mean, variance,
support, validate.

## Example

```ts
binomial.cdf(3, { n: 10, p: 0.5 }); // 0.17187500000000025
```
