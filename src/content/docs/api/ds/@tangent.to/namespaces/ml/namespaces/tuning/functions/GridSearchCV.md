---
title: "GridSearchCV"
---

> **GridSearchCV**(`fitFn`, `scoreFn`, `X`, `y`, `paramGrid`, `options?`): [`SearchResult`](../type-aliases/SearchResult.md) \| `Promise`\<[`SearchResult`](../type-aliases/SearchResult.md)\>

Defined in: [ml/tuning.js:50](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/tuning.js#L50)

Grid search: cross-validates every combination of `paramGrid` on the same
folds and refits the best (highest mean score) on all the data.

With `workers` (an integer above 1, or 'auto') it returns a Promise of the
same result, and MLPRegressor fold fits (also in a Pipeline) run in parallel
through `nn.fitMany` (nn 0.2 or later), bit for bit the sequential fits;
other estimators fit in this thread.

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

### paramGrid

`{ name: [values] }`

### options?

#### folds?

`object`[]

Folds to use instead

#### k?

`number`

Folds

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
