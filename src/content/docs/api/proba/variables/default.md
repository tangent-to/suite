---
title: "default"
---

> **default**: `object`

Defined in: [index.js:133](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/index.js#L133)

Default export: every distribution by name, the `distributions` registry,
`createRng`, `special`, `help` and `version`, bundled for a single import.

## Type Declaration

### bernoulli

> **bernoulli**: [`Distribution`](../interfaces/Distribution.md)\<\{ `p`: `number`; \}, \{ `dp`: `number`; \}\>

Bernoulli distribution: 1 with probability `p`, else 0, with `p` in [0, 1].

Support: {0, 1}. Discrete: logpdf and pdf are the log pmf and pmf, and
dlogpdf has no dx. A `Distribution`: logpdf, pdf, cdf, quantile, dlogpdf,
logDensity, sample, sampleN, mean, variance, support, validate.

#### Example

```ts
bernoulli.pdf(1, { p: 0.3 }); // 0.29999999999999993
```

### beta

> **beta**: [`Distribution`](../interfaces/Distribution.md)\<\{ `alpha`: `number`; `beta`: `number`; \}, \{ `dalpha`: `number`; `dbeta`: `number`; `dx`: `number`; \}\>

Beta distribution with shape parameters `alpha` > 0 and `beta` > 0 (mean
alpha/(alpha+beta)).

Support: (0, 1). A `Distribution`: logpdf, pdf, cdf, quantile, dlogpdf,
logDensity, sample, sampleN, mean, variance, support, validate.

#### Example

```ts
beta.cdf(0.5, { alpha: 2, beta: 3 }); // 0.6875000000000007
```

### binomial

> **binomial**: [`Distribution`](../interfaces/Distribution.md)\<\{ `n`: `number`; `p`: `number`; \}, \{ `dp`: `number`; \}\>

Binomial distribution: successes in `n` independent trials (`n` a
non-negative integer), each succeeding with probability `p` in [0, 1].

Support: {0, 1, ..., n}. Discrete: logpdf and pdf are the log pmf and pmf,
and dlogpdf gives only dp (no dx, no dn). A `Distribution`: logpdf, pdf,
cdf, quantile, dlogpdf, logDensity, sample, sampleN, mean, variance,
support, validate.

#### Example

```ts
binomial.cdf(3, { n: 10, p: 0.5 }); // 0.17187500000000025
```

### chi2

> **chi2**: [`Distribution`](../interfaces/Distribution.md)\<\{ `k`: `number`; \}, \{ `dk`: `number`; `dx`: `number`; \}\>

Chi-squared distribution with `k` > 0 degrees of freedom (not necessarily an
integer).

Support: (0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

#### Example

```ts
chi2.quantile(0.95, { k: 3 }); // 7.814727903251177
```

### createRng

> **createRng**: (`seed?`) => [`Rng`](../interfaces/Rng.md)

Create a seeded random number generator, the `rng` that `sample` and
`sampleN` take.

xoshiro128** seeded through splitmix32: deterministic across platforms,
fast, and good enough for statistical simulation (not for cryptography).

`getState()` returns the generator's position as plain JSON data, and
`setState(state)` puts a generator there, so a long computation (a training
run) can stop, be saved, and resume drawing exactly where it left off.

#### Parameters

##### seed?

`number` = `...`

any number, reduced to an unsigned
  32-bit integer (`seed >>> 0`)

#### Returns

[`Rng`](../interfaces/Rng.md)

`{ float, int, normal, seed, getState, setState }`

#### Example

```ts
const rng = createRng(42);
rng.float();                          // 0.15377165154351735
normal.sampleN({ mu: 0, sigma: 1 }, rng, 1000); // 1000 draws, the same on every run
```

### distributions

> **distributions**: `Readonly`\<\{ `bernoulli`: [`Distribution`](../interfaces/Distribution.md)\<\{ `p`: `number`; \}, \{ `dp`: `number`; \}\>; `beta`: [`Distribution`](../interfaces/Distribution.md)\<\{ `alpha`: `number`; `beta`: `number`; \}, \{ `dalpha`: `number`; `dbeta`: `number`; `dx`: `number`; \}\>; `binomial`: [`Distribution`](../interfaces/Distribution.md)\<\{ `n`: `number`; `p`: `number`; \}, \{ `dp`: `number`; \}\>; `chi2`: [`Distribution`](../interfaces/Distribution.md)\<\{ `k`: `number`; \}, \{ `dk`: `number`; `dx`: `number`; \}\>; `exponential`: [`Distribution`](../interfaces/Distribution.md)\<\{ `lambda`: `number`; \}, \{ `dlambda`: `number`; `dx`: `number`; \}\>; `f`: [`Distribution`](../interfaces/Distribution.md)\<\{ `d1`: `number`; `d2`: `number`; \}, \{ `dd1`: `number`; `dd2`: `number`; `dx`: `number`; \}\>; `gamma`: [`Distribution`](../interfaces/Distribution.md)\<\{ `alpha`: `number`; `beta`: `number`; \}, \{ `dalpha`: `number`; `dbeta`: `number`; `dx`: `number`; \}\>; `halfnormal`: [`Distribution`](../interfaces/Distribution.md)\<\{ `sigma`: `number`; \}, \{ `dsigma`: `number`; `dx`: `number`; \}\>; `lognormal`: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>; `normal`: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>; `poisson`: [`Distribution`](../interfaces/Distribution.md)\<\{ `lambda`: `number`; \}, \{ `dlambda`: `number`; \}\>; `studentT`: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `nu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dnu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>; `uniform`: [`Distribution`](../interfaces/Distribution.md)\<\{ `high`: `number`; `low`: `number`; \}, \{ `dhigh`: `number`; `dlow`: `number`; `dx`: `number`; \}\>; \}\>

Every distribution, keyed by its name, for looking one up from a string.

#### Example

```ts
distributions['gamma'].mean({ alpha: 2, beta: 0.5 }); // 4
```

### exponential

> **exponential**: [`Distribution`](../interfaces/Distribution.md)\<\{ `lambda`: `number`; \}, \{ `dlambda`: `number`; `dx`: `number`; \}\>

Exponential distribution with rate `lambda` > 0 (mean 1/lambda; not the
scale).

Support: [0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

#### Example

```ts
exponential.cdf(1, { lambda: 2 }); // 0.8646647167633873
```

### f

> **f**: [`Distribution`](../interfaces/Distribution.md)\<\{ `d1`: `number`; `d2`: `number`; \}, \{ `dd1`: `number`; `dd2`: `number`; `dx`: `number`; \}\>

F (Fisher-Snedecor) distribution with numerator and denominator degrees of
freedom `d1` > 0 and `d2` > 0.

Support: (0, Infinity). The mean is NaN for d2 <= 2; the variance is
Infinity for 2 < d2 <= 4 and NaN for d2 <= 2. A `Distribution`: logpdf, pdf,
cdf, quantile, dlogpdf, logDensity, sample, sampleN, mean, variance,
support, validate.

#### Example

```ts
f.cdf(3, { d1: 5, d2: 10 }); // 0.9344424379061559
```

### gamma

> **gamma**: [`Distribution`](../interfaces/Distribution.md)\<\{ `alpha`: `number`; `beta`: `number`; \}, \{ `dalpha`: `number`; `dbeta`: `number`; `dx`: `number`; \}\>

Gamma distribution with shape `alpha` > 0 and rate `beta` > 0 (mean
alpha/beta; scipy's scale is 1/beta).

Support: (0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

#### Example

```ts
gamma.quantile(0.95, { alpha: 2, beta: 0.5 }); // 9.487729036781156
```

### halfnormal

> **halfnormal**: [`Distribution`](../interfaces/Distribution.md)\<\{ `sigma`: `number`; \}, \{ `dsigma`: `number`; `dx`: `number`; \}\>

Half-normal distribution: |Z| with Z ~ Normal(0, `sigma`), `sigma` > 0 the
standard deviation of Z.

Support: [0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

#### Example

```ts
halfnormal.mean({ sigma: 1 }); // 0.7978845608028654, sigma * sqrt(2/pi)
```

### help

> **help**: (`name?`) => `Promise`\<`string`\>

This package's documentation, for where the README is out of reach, such
as a notebook, and for coding assistants.

#### Parameters

##### name?

`string`

an export, such as `'normal'`

#### Returns

`Promise`\<`string`\>

its declaration, options and examples; without
  `name`, the overview and a line per export

#### Example

```ts
await help();           // overview and index
await help('normal');  // one export in full
```

### lognormal

> **lognormal**: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>

Log-normal distribution: ln X ~ Normal(`mu`, `sigma`), so `mu` and
`sigma` > 0 are the mean and standard deviation of ln X, not of X.

Support: (0, Infinity). A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

#### Example

```ts
lognormal.mean({ mu: 0, sigma: 1 }); // 1.6487212707001282, exp(mu + sigma^2/2)
```

### normal

> **normal**: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>

Normal (Gaussian) distribution with mean `mu` and standard deviation
`sigma` > 0 (not the variance).

Support: the real line. A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

#### Example

```ts
normal.cdf(1.96, { mu: 0, sigma: 1 }); // 0.9750021048517796
```

### poisson

> **poisson**: [`Distribution`](../interfaces/Distribution.md)\<\{ `lambda`: `number`; \}, \{ `dlambda`: `number`; \}\>

Poisson distribution with rate (and mean) `lambda` > 0.

Support: {0, 1, 2, ...}. Discrete: logpdf and pdf are the log pmf and pmf,
and dlogpdf has no dx. A `Distribution`: logpdf, pdf, cdf, quantile,
dlogpdf, logDensity, sample, sampleN, mean, variance, support, validate.

#### Example

```ts
poisson.cdf(2, { lambda: 3 }); // 0.4231900811268444
```

### special

> **special**: [`special`](../@tangent.to/namespaces/special/README.md)

Special functions underpinning the distribution numerics:
log-gamma, digamma, regularized incomplete gamma/beta and their
inverses, erf/erfc, and the inverse normal CDF.

Implemented from the standard published algorithms (Lanczos
approximation; series and modified-Lentz continued fractions for the
incomplete functions; Acklam's rational approximation with Halley
refinement for the normal quantile). Accuracy targets are 1e-12 or
better across the usual parameter ranges; the scipy comparison suite
enforces this.

### studentT

> **studentT**: [`Distribution`](../interfaces/Distribution.md)\<\{ `mu`: `number`; `nu`: `number`; `sigma`: `number`; \}, \{ `dmu`: `number`; `dnu`: `number`; `dsigma`: `number`; `dx`: `number`; \}\>

Student's t distribution with `nu` > 0 degrees of freedom, location `mu` and
scale `sigma` > 0 (not the standard deviation).

Support: the real line. The mean is NaN for nu <= 1; the variance, sigma^2
nu/(nu-2), is Infinity for 1 < nu <= 2 and NaN for nu <= 1. A
`Distribution`: logpdf, pdf, cdf, quantile, dlogpdf, logDensity, sample,
sampleN, mean, variance, support, validate.

#### Example

```ts
studentT.quantile(0.975, { nu: 10, mu: 0, sigma: 1 }); // 2.228138851986275
```

### uniform

> **uniform**: [`Distribution`](../interfaces/Distribution.md)\<\{ `high`: `number`; `low`: `number`; \}, \{ `dhigh`: `number`; `dlow`: `number`; `dx`: `number`; \}\>

Continuous uniform distribution on [`low`, `high`], with `low` < `high`.

Support: [low, high], endpoints included. A `Distribution`: logpdf, pdf,
cdf, quantile, dlogpdf, logDensity, sample, sampleN, mean, variance,
support, validate.

#### Example

```ts
uniform.quantile(0.25, { low: 0, high: 10 }); // 2.5
```

### version

> **version**: `string`

This package's version.
