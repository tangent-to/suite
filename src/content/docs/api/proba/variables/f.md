---
title: "f"
---

> `const` **f**: [`Distribution`](../interfaces/Distribution.md)\<\{ `d1`: `number`; `d2`: `number`; \}, \{ `dd1`: `number`; `dd2`: `number`; `dx`: `number`; \}\>

Defined in: [f.js:50](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/f.js#L50)

F (Fisher-Snedecor) distribution with numerator and denominator degrees of
freedom `d1` > 0 and `d2` > 0.

Support: (0, Infinity). The mean is NaN for d2 <= 2; the variance is
Infinity for 2 < d2 <= 4 and NaN for d2 <= 2. A `Distribution`: logpdf, pdf,
cdf, quantile, dlogpdf, logDensity, sample, sampleN, mean, variance,
support, validate.

## Example

```ts
f.cdf(3, { d1: 5, d2: 10 }); // 0.9344424379061559
```
