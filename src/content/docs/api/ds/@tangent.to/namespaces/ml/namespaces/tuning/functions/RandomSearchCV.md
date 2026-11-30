---
title: "RandomSearchCV"
---

> **RandomSearchCV**(`fitFn`, `scoreFn`, `X`, `y`, `paramDistributions`, `options?`): [`SearchResult`](../type-aliases/SearchResult.md) \| `Promise`\<[`SearchResult`](../type-aliases/SearchResult.md)\>

Defined in: [ml/tuning.js:106](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/tuning.js#L106)

Random search: cross-validates `nIter` parameter sets drawn from
`paramDistributions` on the same folds and refits the best (highest mean
score) on all the data; `workers` as for `GridSearchCV`.

## Parameters

### fitFn

(`X`, `y`, `params`) => `any`

Fits and returns a model

### scoreFn

(`model`, `X`, `y`) => `number`

Higher is better

### X

`any`[][] \| \{ `data`: `any`[]; `X`: `string`[]; `y`: `string`; \}

Feature matrix, or a table (then `y` is null;
  a label column reaches `fitFn` and `scoreFn` as the labels, not codes)

### y

`any`[]

Targets

### paramDistributions

`{ name: [values] }` (drawn uniformly) or
  `{ name: distributions.loguniform(1e-4, 1e-1) }`

### options?

#### folds?

`object`[]

Folds to use instead

#### k?

`number`

Folds

#### nIter?

`number`

Parameter sets to try

#### seed?

`number`

Seeds the fold shuffle (and the random draws)

#### shuffle?

`boolean`

#### verbose?

`boolean`

Log progress to the console

#### workers?

`number` \| `"auto"`

Above 1 or 'auto': returns a Promise

## Returns

[`SearchResult`](../type-aliases/SearchResult.md) \| `Promise`\<[`SearchResult`](../type-aliases/SearchResult.md)\>
