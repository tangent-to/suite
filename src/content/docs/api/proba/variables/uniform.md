---
title: "uniform"
---

> `const` **uniform**: [`Distribution`](../interfaces/Distribution.md)\<\{ `high`: `number`; `low`: `number`; \}, \{ `dhigh`: `number`; `dlow`: `number`; `dx`: `number`; \}\>

Defined in: [uniform.js:32](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/uniform.js#L32)

Continuous uniform distribution on [`low`, `high`], with `low` < `high`.

Support: [low, high], endpoints included. A `Distribution`: logpdf, pdf,
cdf, quantile, dlogpdf, logDensity, sample, sampleN, mean, variance,
support, validate.

## Example

```ts
uniform.quantile(0.25, { low: 0, high: 10 }); // 2.5
```
