---
title: "distributions"
---

> `const` **distributions**: `Readonly`\<\{ `bernoulli`: [`Distribution`](../interfaces/Distribution.md)\<\{ `p`: `number`; \}, \{ `dp`: `number`; \}\>; `beta`: [`Distribution`](../interfaces/Distribution.md)\<\{ `alpha`: `number`; `beta`: `number`; \}, \{ `dalpha`: `number`; `dbeta`: `number`; `dx`: `number`; \}\>; `binomial`: [`Distribution`](../interfaces/Distribution.md)\<\{ `n`: `number`; `p`: `number`; \}, \{ `dp`: `number`; \}\>; `chi2`: [`Distribution`](../interfaces/Distribution.md)\<\{ `k`: `number`; \}, \{ `dk`: `number`; `dx`: `number`; \}\>; `exponential`: [`Distribution`](../interfaces/Distribution.md)\<\{ `lambda`: `number`; \}, \{ `dlambda`: `number`; `dx`: `number`; \}\>; `f`: [`Distribution`](../interfaces/Distribution.md)\<\{ `d1`: `number`; `d2`: `number`; \}, \{ `dd1`: `number`; `dd2`: `number`; `dx`: `number`; \}\>; `gamma`: [`Distribution`](../interfaces/Distribution.md)\<\{ `alpha`: `number`; `beta`: `number`; \}, \{ `dalpha`: `number`; `dbeta`: `number`; `dx`: `number`; \}\>; `halfnormal`: [`Distribution`](../interfaces/Distribution.md)\<\{ `sigma`: `number`; \}, \{ `dsigma`: `number`; `dx`: `number`; \}\>; `lognormal`: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>; `normal`: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>; `poisson`: [`Distribution`](../interfaces/Distribution.md)\<\{ `lambda`: `number`; \}, \{ `dlambda`: `number`; \}\>; `studentT`: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `nu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dnu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>; `uniform`: [`Distribution`](../interfaces/Distribution.md)\<\{ `high`: `number`; `low`: `number`; \}, \{ `dhigh`: `number`; `dlow`: `number`; `dx`: `number`; \}\>; \}\>

Defined in: [index.js:110](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L110)

Every distribution, keyed by its name, for looking one up from a string.

## Example

```ts
distributions['gamma'].mean({ alpha: 2, beta: 0.5 }); // 4
```
