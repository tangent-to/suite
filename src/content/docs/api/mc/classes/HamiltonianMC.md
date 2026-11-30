---
title: "HamiltonianMC"
---

Defined in: [samplers/hmc.js:26](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/hmc.js#L26)

Hamiltonian Monte Carlo (HMC) sampler

Uses gradient information for efficient exploration of the posterior.
HMC simulates Hamiltonian dynamics to propose distant states with high acceptance probability.

**Hamiltonian**:
$$
H(\theta, p) = -\log p(\theta|y) + \frac{1}{2}p^T p
$$
where $\theta$ is position (parameters), $p$ is momentum.

**Leapfrog integrator** preserves volume and is reversible:
1. Half-step momentum: $p_{i+1/2} = p_i + \frac{\epsilon}{2}\nabla_\theta \log p(\theta_i|y)$
2. Full-step position: $\theta_{i+1} = \theta_i + \epsilon p_{i+1/2}$
3. Half-step momentum: $p_{i+1} = p_{i+1/2} + \frac{\epsilon}{2}\nabla_\theta \log p(\theta_{i+1}|y)$

## See

[Conceptual Introduction to HMC](https://arxiv.org/abs/1701.02434|A)

## Constructors

### Constructor

> **new HamiltonianMC**(`stepSize?`, `nSteps?`): `HamiltonianMC`

Defined in: [samplers/hmc.js:39](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/hmc.js#L39)

Accepts either positional arguments or a single options object.

#### Parameters

##### stepSize?

`any` = `0.01`

Leapfrog step size (epsilon), or an options
  object `{ stepSize, nSteps }`

##### nSteps?

`number` = `10`

Number of leapfrog steps (L)

#### Returns

`HamiltonianMC`

#### Examples

```ts
new HamiltonianMC(0.01, 10)
```

```ts
new HamiltonianMC({ stepSize: 0.01, nSteps: 10 })
```

## Properties

### nSteps

> **nSteps**: `number`

Defined in: [samplers/hmc.js:46](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/hmc.js#L46)

***

### stepSize

> **stepSize**: `any`

Defined in: [samplers/hmc.js:45](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/hmc.js#L45)

## Methods

### getParams()

> **getParams**(): `object`

Defined in: [samplers/hmc.js:53](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/hmc.js#L53)

Get the sampler's configuration.

#### Returns

`object`

##### nSteps

> **nSteps**: `number`

##### stepSize

> **stepSize**: `number`

***

### hamiltonian()

> **hamiltonian**(`position`, `momentum`, `model`): `number`

Defined in: [samplers/hmc.js:115](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/hmc.js#L115)

Compute Hamiltonian (total energy)

#### Parameters

##### position

`any`

Current position

##### momentum

`any`

Current momentum

##### model

`Model`

The probabilistic model

#### Returns

`number`

Hamiltonian value

***

### leapfrog()

> **leapfrog**(`position`, `momentum`, `model`): `any`

Defined in: [samplers/hmc.js:64](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/hmc.js#L64)

Leapfrog integrator for Hamiltonian dynamics

#### Parameters

##### position

`any`

Current position (parameters)

##### momentum

`any`

Current momentum

##### model

`Model`

The probabilistic model

#### Returns

`any`

New position and momentum

***

### sample()

> **sample**(`userModel`, `userInitialValues`, `nSamples?`, `burnIn?`, `thin?`): `any`

Defined in: [samplers/hmc.js:146](https://github.com/tangent-to/mc/blob/e23e409f22beb842f52cf551e1848dd6c000eb32/src/samplers/hmc.js#L146)

Run HMC sampling.

The sampling controls may be passed positionally or as a single options
object. When an options object is supplied as the third argument, the
`burnIn` and `thin` positional arguments are ignored in favour of the
object's fields.

With `chains > 1`, the model is serialized and sampled on one worker per
chain: the call returns a Promise of `{ trace, byChain, chains,
acceptanceRates, seeds, parallel, parallelReason }`, pooled and per chain.
With one chain, or the positional form, it returns the trace synchronously.

#### Parameters

##### userModel

`any`

##### userInitialValues

`any`

##### nSamples?

`number` \| \{ `burnIn?`: `number`; `chains?`: `number`; `nSamples?`: `number`; `nWarmup?`: `number`; `thin?`: `number`; `verbose?`: `boolean`; \}

Number of samples, or an options object

##### burnIn?

`number` = `500`

Burn-in samples to discard (positional form)

##### thin?

`number` = `1`

Thinning interval (positional form)

#### Returns

`any`

Trace, or a Promise of the pooled and per-chain results when `chains > 1`

#### Examples

```ts
hmc.sample(model, { mu: 0 }, 1000, 500, 1)
```

```ts
hmc.sample(model, { mu: 0 }, { nSamples: 1000, burnIn: 500, thin: 1 })
```

```ts
const fit = await hmc.sample(model, { mu: 0 }, { chains: 4 })
```
