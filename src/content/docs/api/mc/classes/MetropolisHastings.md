---
title: "MetropolisHastings"
---

Defined in: [samplers/metropolis.js:22](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/metropolis.js#L22)

Metropolis-Hastings MCMC sampler

A simple but effective MCMC algorithm for sampling from posterior distributions.

**Algorithm**: At each iteration, a proposal $\theta'$ is generated from a symmetric
proposal distribution $q(\theta'|\theta) = \mathcal{N}(\theta, \sigma^2)$.
The proposal is accepted with probability:
$$
\alpha = \min\left(1, \frac{p(\theta'|y)}{p(\theta|y)}\right)
$$

**Optimal acceptance rate**: Target ~23.4% for high-dimensional problems, 44% for 1D.

## See

[https://en.wikipedia.org/wiki/Metropolis%E2%80%93Hastings\_algorithm\|Metropolis-Hastings](https://en.wikipedia.org/wiki/Metropolis%E2%80%93Hastings_algorithm|Metropolis-Hastings)

## Constructors

### Constructor

> **new MetropolisHastings**(`proposalStd?`): `MetropolisHastings`

Defined in: [samplers/metropolis.js:34](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/metropolis.js#L34)

Accepts either a positional argument or a single options object.

#### Parameters

##### proposalStd?

`any` = `0.1`

Standard deviation for the Gaussian
  proposal distribution, or an options object `{ proposalStd }`

#### Returns

`MetropolisHastings`

#### Examples

```ts
new MetropolisHastings(0.5)
```

```ts
new MetropolisHastings({ proposalStd: 0.5 })
```

## Properties

### proposalStd

> **proposalStd**: `any`

Defined in: [samplers/metropolis.js:38](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/metropolis.js#L38)

## Methods

### getParams()

> **getParams**(): `object`

Defined in: [samplers/metropolis.js:45](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/metropolis.js#L45)

Get the sampler's configuration.

#### Returns

`object`

##### proposalStd

> **proposalStd**: `number`

***

### sample()

> **sample**(`model`, `initialValues`, `nSamples?`, `burnIn?`, `thin?`): `any`

Defined in: [samplers/metropolis.js:76](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/metropolis.js#L76)

Run Metropolis-Hastings sampling.

The sampling controls may be passed positionally or as a single options
object. When an options object is supplied as the third argument, the
`burnIn` and `thin` positional arguments are ignored in favour of the
object's fields.

With `chains > 1`, the model is serialized and sampled on one worker per
chain: the call returns a Promise of `{ trace, byChain, chains,
acceptanceRates, seeds, parallel, parallelReason }`, pooled and per chain.
With one chain, or the positional form, it returns the trace synchronously.

#### Parameters

##### model

`Model`

The probabilistic model

##### initialValues

`any`

Initial parameter values

##### nSamples?

`number` \| \{ `burnIn?`: `number`; `chains?`: `number`; `nSamples?`: `number`; `nWarmup?`: `number`; `thin?`: `number`; `verbose?`: `boolean`; \}

Number of samples, or an options object

##### burnIn?

`number` = `500`

Burn-in samples to discard (positional form)

##### thin?

`number` = `1`

Thinning interval, keep every nth sample (positional form)

#### Returns

`any`

Trace, or a Promise of the pooled and per-chain results when `chains > 1`

#### Examples

```ts
mh.sample(model, { mu: 0 }, 1000, 500, 1)
```

```ts
mh.sample(model, { mu: 0 }, { nSamples: 1000, burnIn: 500, thin: 1 })
```

```ts
const fit = await mh.sample(model, { mu: 0 }, { chains: 4 })
```

***

### tuneProposal()

> **tuneProposal**(`currentAcceptanceRate`): `number`

Defined in: [samplers/metropolis.js:160](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/metropolis.js#L160)

Tune the proposal standard deviation to achieve target acceptance rate

#### Parameters

##### currentAcceptanceRate

`number`

Current acceptance rate

#### Returns

`number`

New proposal standard deviation
