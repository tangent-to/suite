---
title: "bernoulli"
---

> `const` **bernoulli**: [`Distribution`](../interfaces/Distribution.md)\<\{ `p`: `number`; \}, \{ `dp`: `number`; \}\>

Defined in: [bernoulli.js:20](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/bernoulli.js#L20)

Bernoulli distribution: 1 with probability `p`, else 0, with `p` in [0, 1].

Support: {0, 1}. Discrete: logpdf and pdf are the log pmf and pmf, and
dlogpdf has no dx. A `Distribution`: logpdf, pdf, cdf, quantile, dlogpdf,
logDensity, sample, sampleN, mean, variance, support, validate.

## Example

```ts
bernoulli.pdf(1, { p: 0.3 }); // 0.29999999999999993
```
