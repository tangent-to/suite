---
title: "GLM"
---

Defined in: [stats/estimators/GLM.js:102](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L102)

Generalized linear model, with optional random effects, fitted as R's
`glm()`, lme4's `lmer()`/`glmer()` or `nnet::multinom()`.

Data: `fit(X, y)` with numeric arrays, or a table (an array of row objects,
or an Arquero table) with an R formula, `fit('y ~ x1 + x2', rows)`, or with
column names, `fit({ X: ['x1', 'x2'], y: 'y', data: rows })`.

Formulas: `+`, `:`, `*`, `0 +` or `- 1`, `log(x)`, `I(x^2)`, `poly(x, 3)`.
String and boolean columns, `factor(x)` and `C(x)` are factors coded as R's
`model.matrix` (treatment contrasts, first level in code-point order as
reference; columns named as R's, `speciesGentoo`). Random effects in lme4
syntax: `(1 | g)`, `(x | g)`, `(0 + x | g)`, `(x || g)`, `(1 | a/b)`. Rows
missing a formula variable are dropped, as R's `na.omit`.

Mixed models: gaussian (identity link) as `lmer` (REML unless
`REML: false`), binomial and poisson as `glmer` (Laplace); other families
are refused.

After `fit`: `coefficients`, `logLik`, `aic`, `bic` (R's `logLik()`,
`AIC()`, `BIC()`), `summary()`, `confint()`, `pvalues()`, `predict()`,
`score()`. The whole fit is `glm._model`: `coefficients`,
`standardErrors`, `logLikelihood`, `aic`, `bic` and `df`, `deviance`,
`nullDeviance`, `dispersion`, `dfResidual`, `fitted`, `residuals`, `n`;
one-vs-rest fits keep one GLM per class in `glm._models`; mixed models:
`fixedEffects`, `varianceComponents`
(`{ group, name, variance, sd }`), `ranef` (`{ group, names, levels,
values }`), `sigma`, `REMLcriterion`, `singular`.

## Example

```ts
const glm = new stats.GLM({ family: 'binomial' });
glm.fit('male ~ mass', rows);   // rows: [{ male: true, mass: 3750 }, ...]
glm.coefficients;               // [-6.33, 0.00147]: (Intercept), mass
glm.summary();                  // R-style text: estimates, SEs, z values, p-values, AIC, BIC
glm.aic;                        // as R's AIC(glm(male ~ mass, binomial))
glm.predict({ data: rows });    // P(male), NaN where mass is missing
```

## Extends

- `Estimator`

## Constructors

### Constructor

> **new GLM**(`params?`): `GLM`

Defined in: [stats/estimators/GLM.js:129](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L129)

#### Parameters

##### params?

###### alpha?

`number`

Significance level of the confidence intervals in `summary` and `confint`

###### compress?

`boolean`

Shrink the stored fit to save memory

###### dispersion?

`number` \| `"estimate"` \| `"fixed"`

Estimated from Pearson residuals (1 for
  binomial and poisson), fixed at 1, or a given value

###### family?

`"gaussian"` \| `"binomial"` \| `"poisson"` \| `"gamma"` \| `"inverse_gaussian"` \| `"negative_binomial"`

###### intercept?

`boolean`

Include an intercept

###### keepFittedValues?

`boolean`

Keep fitted values and residuals

###### link?

`"identity"` \| `"log"` \| `"logit"` \| `"probit"` \| `"inverse"` \| `"inverse_squared"` \| `"sqrt"`

Defaults to the
  family's canonical link (identity, logit, log, inverse, inverse_squared, log)

###### maxIter?

`number`

Maximum IRLS iterations (mixed models: Newton steps of the final optimization)

###### multiclass?

`"ovr"` \| `"multinomial"`

Binomial family, response of three or more
  classes: one multinomial logit as `nnet::multinom` (first class the reference), or one-vs-rest models
  (`'ovr'`: R's `glm(binomial)` on each class's indicator, normalized to sum to one in `predict`)

###### randomEffects?

`any`

Random effects for array fits: `{ intercept: groups, slopes: { name:
  { groups, values } } }`, each an independent term. With a formula, write them in the formula instead

###### regularization?

\{ `alpha`: `number`; `l1_ratio?`: `number`; \}

Ridge penalty `alpha` (intercept not
  penalized); `l1_ratio` must be 0, L1 is not implemented

###### regularization.alpha

`number`

###### regularization.l1_ratio?

`number`

###### REML?

`boolean`

Gaussian mixed models: REML (the default, as lmer) or ML (`false`)

###### theta?

`number`

Negative binomial theta

###### tol?

`number`

Convergence tolerance; 1e-8, or 1e-6 with `randomEffects`

###### warnLargeDataset?

`boolean`

Column-name fits: `console.warn` for over 10,000 rows in a
  browser, or many predictors

###### warnOnNoConvergence?

`boolean`

`console.warn` when the fit does not converge

#### Returns

`GLM`

#### Overrides

`Estimator.constructor`

## Properties

### \_classes

> **\_classes**: `any`

Defined in: [stats/estimators/GLM.js:165](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L165)

***

### \_columnsX

> **\_columnsX**: `any`

Defined in: [stats/estimators/GLM.js:170](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L170)

***

### \_columnY

> **\_columnY**: `any`

Defined in: [stats/estimators/GLM.js:171](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L171)

***

### \_formula

> **\_formula**: `any`

Defined in: [stats/estimators/GLM.js:266](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L266)

***

### \_formulaIntercept

> **\_formulaIntercept**: `any`

Defined in: [stats/estimators/GLM.js:269](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L269)

***

### \_indicatorColumns

> **\_indicatorColumns**: `any`

Defined in: [stats/estimators/GLM.js:714](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L714)

***

### \_isMixed

> **\_isMixed**: `boolean`

Defined in: [stats/estimators/GLM.js:169](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L169)

***

### \_isMulticlass

> **\_isMulticlass**: `boolean`

Defined in: [stats/estimators/GLM.js:167](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L167)

***

### \_isMultinomial

> **\_isMultinomial**: `boolean`

Defined in: [stats/estimators/GLM.js:347](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L347)

***

### \_isMultiOutput

> **\_isMultiOutput**: `boolean`

Defined in: [stats/estimators/GLM.js:168](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L168)

***

### \_model

> **\_model**: `any`

Defined in: [stats/estimators/GLM.js:163](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L163)

***

### \_models

> **\_models**: `object`

Defined in: [stats/estimators/GLM.js:164](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L164)

***

### \_omitted

> **\_omitted**: `any`

Defined in: [stats/estimators/GLM.js:267](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L267)

***

### \_responseLevels

> **\_responseLevels**: `string`[]

Defined in: [stats/estimators/GLM.js:270](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L270)

***

### \_state

> **\_state**: `object`

Defined in: [core/estimators/estimator.js:39](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L39)

#### Inherited from

`Estimator._state`

***

### \_targetNames

> **\_targetNames**: `any`

Defined in: [stats/estimators/GLM.js:166](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L166)

***

### \_warnings

> **\_warnings**: `any`[]

Defined in: [core/estimators/estimator.js:41](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L41)

#### Inherited from

[`OneSampleTTest`](OneSampleTTest.md).[`_warnings`](OneSampleTTest.md#_warnings)

***

### \_xlevels

> **\_xlevels**: `any`

Defined in: [stats/estimators/GLM.js:268](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L268)

***

### fitted

> **fitted**: `boolean`

Defined in: [core/estimators/estimator.js:37](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L37)

#### Inherited from

[`OneSampleTTest`](OneSampleTTest.md).[`fitted`](OneSampleTTest.md#fitted)

***

### params

> **params**: `object`

Defined in: [stats/estimators/GLM.js:133](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L133)

#### alpha

> **alpha**: `number` = `0.05`

#### compress

> **compress**: `boolean` = `false`

#### dispersion

> **dispersion**: `string` \| `number` = `'estimate'`

#### family

> **family**: `string` = `'gaussian'`

#### intercept

> **intercept**: `boolean` = `true`

#### keepFittedValues

> **keepFittedValues**: `boolean` = `true`

#### link

> **link**: `"identity"` \| `"log"` \| `"logit"` \| `"probit"` \| `"inverse"` \| `"inverse_squared"` \| `"sqrt"` = `null`

#### maxIter

> **maxIter**: `number` = `100`

#### multiclass

> **multiclass**: `"ovr"` \| `"multinomial"` = `null`

#### randomEffects

> **randomEffects**: `any` = `null`

#### regularization

> **regularization**: `object` = `null`

##### regularization.alpha

> **alpha**: `number`

##### regularization.l1\_ratio?

> `optional` **l1\_ratio?**: `number`

#### REML

> **REML**: `boolean` = `null`

#### theta

> **theta**: `number` = `1`

#### tol

> **tol**: `number` = `null`

#### warnLargeDataset

> **warnLargeDataset**: `boolean` = `true`

#### warnOnNoConvergence

> **warnOnNoConvergence**: `boolean` = `true`

#### Inherited from

[`OneSampleTTest`](OneSampleTTest.md).[`params`](OneSampleTTest.md#params)

## Accessors

### aic

#### Get Signature

> **get** **aic**(): `number`

Defined in: [stats/estimators/GLM.js:200](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L200)

Akaike information criterion, as R's `AIC()`: `-2 logLik + 2 df`.
`null` before `fit` and for one-vs-rest fits.

##### Returns

`number`

***

### bic

#### Get Signature

> **get** **bic**(): `number`

Defined in: [stats/estimators/GLM.js:209](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L209)

Bayesian information criterion, as R's `BIC()`: `-2 logLik + log(n) df`,
n the rows with nonzero weight. `null` before `fit` and for one-vs-rest fits.

##### Returns

`number`

***

### coefficients

#### Get Signature

> **get** **coefficients**(): `any`

Defined in: [stats/estimators/GLM.js:179](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L179)

Fitted coefficients, intercept first (mixed models: the fixed effects);
multinomial: one row per non-reference class. `null` before `fit`.

##### Returns

`any`

***

### intercept

#### Get Signature

> **get** **intercept**(): `boolean`

Defined in: [stats/estimators/GLM.js:217](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L217)

Whether the model has an intercept (the `intercept` option).

##### Returns

`boolean`

***

### logLik

#### Get Signature

> **get** **logLik**(): `number`

Defined in: [stats/estimators/GLM.js:191](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L191)

Log-likelihood at the fit, as R's `logLik()`: of `glm()` (the families
with an estimated dispersion count it among the `df`), `lmer()` (REML
unless `REML: false`), `glmer()` or `nnet::multinom()`. `null` before
`fit` and for one-vs-rest fits (one model per class: see their summaries).

##### Returns

`number`

## Methods

### \_extractColumn()

> **\_extractColumn**(`columnName`, `_data`, `rows`): `any`

Defined in: [stats/estimators/GLM.js:1052](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1052)

Extract a column from table data

#### Parameters

##### columnName

`any`

##### \_data

`any`

##### rows

`any`

#### Returns

`any`

***

### \_getCoefLabels()

> **\_getCoefLabels**(): `any`[]

Defined in: [stats/estimators/GLM.js:2122](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L2122)

Get coefficient labels

#### Returns

`any`[]

***

### \_parseRandomEffects()

> **\_parseRandomEffects**(`opts`, `rows`): `object`

Defined in: [stats/estimators/GLM.js:1025](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1025)

Parse random effects specification from table-style input

#### Parameters

##### opts

`any`

##### rows

`any`

#### Returns

`object`

##### intercept

> **intercept**: `any`

##### slopes

> **slopes**: `object`

***

### \_prepareArgsForFit()

> **\_prepareArgsForFit**(`args?`): \{ `columns?`: `undefined`; `columnsX`: `any`[]; `prepared`: `boolean`; `raw?`: `undefined`; `rows`: `any`[]; `X`: `any`[][]; `y`: `any`[]; \} \| \{ `columns`: `any`[]; `columnsX?`: `undefined`; `prepared`: `boolean`; `raw?`: `undefined`; `rows`: `any`[]; `X`: `any`[][]; `y?`: `undefined`; \} \| \{ `columns?`: `undefined`; `columnsX?`: `undefined`; `prepared?`: `undefined`; `raw`: `any`[]; `rows?`: `undefined`; `X?`: `undefined`; `y?`: `undefined`; \}

Defined in: [core/estimators/estimator.js:413](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L413)

Convenience helper: parse arguments passed to fit/predict/transform.

Supports declarative table-style inputs:
 - fit({ X, y, data, omit_missing })
 - fit({ data, columns, ... })

Returns an object { X, y, prepared, rows } where X/y are numeric arrays
if preparation was required, otherwise returns the original values.

Note: this helper only prepares numeric matrices/vectors using core table utilities;
it does not perform encoding of categorical predictors.

#### Parameters

##### args?

`any`[] = `[]`

#### Returns

\{ `columns?`: `undefined`; `columnsX`: `any`[]; `prepared`: `boolean`; `raw?`: `undefined`; `rows`: `any`[]; `X`: `any`[][]; `y`: `any`[]; \} \| \{ `columns`: `any`[]; `columnsX?`: `undefined`; `prepared`: `boolean`; `raw?`: `undefined`; `rows`: `any`[]; `X`: `any`[][]; `y?`: `undefined`; \} \| \{ `columns?`: `undefined`; `columnsX?`: `undefined`; `prepared?`: `undefined`; `raw`: `any`[]; `rows?`: `undefined`; `X?`: `undefined`; `y?`: `undefined`; \}

#### Inherited from

`Estimator._prepareArgsForFit`

***

### \_repr\_html\_()

> **\_repr\_html\_**(): `string`

Defined in: [stats/estimators/GLM.js:1616](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1616)

Jupyter notebook display support
Returns HTML representation for better notebook rendering

#### Returns

`string`

#### Overrides

`Estimator._repr_html_`

***

### \_summaryGLM()

> **\_summaryGLM**(`alpha?`): `string`

Defined in: [stats/estimators/GLM.js:1639](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1639)

Format GLM summary

#### Parameters

##### alpha?

`number` = `0.05`

#### Returns

`string`

***

### \_summaryGLMHTML()

> **\_summaryGLMHTML**(): `string`

Defined in: [stats/estimators/GLM.js:1853](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1853)

Format GLM summary as HTML for Jupyter

#### Returns

`string`

***

### \_summaryGLMM()

> **\_summaryGLMM**(`alpha?`): `string`

Defined in: [stats/estimators/GLM.js:1923](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1923)

Format GLMM summary as lme4's: lmer with t values and no p-values, glmer
with z values and Wald p-values

#### Parameters

##### alpha?

`number` = `0.05`

#### Returns

`string`

***

### \_summaryGLMMHTML()

> **\_summaryGLMMHTML**(): `string`

Defined in: [stats/estimators/GLM.js:2019](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L2019)

Format GLMM summary as HTML for Jupyter

#### Returns

`string`

***

### \_summaryMulticlass()

> **\_summaryMulticlass**(`alpha?`): `string`

Defined in: [stats/estimators/GLM.js:1706](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1706)

Format multiclass GLM summary

#### Parameters

##### alpha?

`number` = `0.05`

#### Returns

`string`

***

### \_summaryMultiOutput()

> **\_summaryMultiOutput**(`alpha?`): `string`

Defined in: [stats/estimators/GLM.js:1729](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1729)

Format multi-output GLM summary

#### Parameters

##### alpha?

`number` = `0.05`

#### Returns

`string`

***

### \_summaryTrueMultinomial()

> **\_summaryTrueMultinomial**(`alpha?`): `string`

Defined in: [stats/estimators/GLM.js:1770](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1770)

Format true multinomial logistic regression summary

#### Parameters

##### alpha?

`number` = `0.05`

#### Returns

`string`

***

### clearWarnings()

> **clearWarnings**(): `void`

Defined in: [core/estimators/estimator.js:151](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L151)

Clear all warnings

#### Returns

`void`

#### Inherited from

`Estimator.clearWarnings`

***

### confint()

> **confint**(`alpha?`): `object`[]

Defined in: [stats/estimators/GLM.js:1493](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1493)

Wald confidence intervals of the coefficients with normal quantiles,
for every family: R's `confint.default()` (mixed models: lme4's
`confint(method = 'Wald')`). Not R's `confint()` of a glm, which profiles
the likelihood (MASS), nor of an lm, which uses t quantiles. Where the
dispersion is estimated, `summary()`'s interval column uses t quantiles
on the residual df instead, so the two differ there.

#### Parameters

##### alpha?

`number` = `null`

Significance level; defaults to the `alpha` option (0.05)

#### Returns

`object`[]

One per coefficient

***

### fit()

#### Call Signature

> **fit**(`formula`, `data`, `options?`): `GLM`

Defined in: [stats/estimators/GLM.js:239](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L239)

Fit the model.

- `fit('y ~ x1 + x2', data, { weights, offset })`: R formula on a table
- `fit({ formula, data, weights, offset })`: the same
- `fit({ X: ['x1', 'x2'], y: 'y', data, groups, weights, offset })`: column
  names; `groups` is a column of random intercepts; `y` an array of
  columns fits one model per column
- `fit(X, y, weights, offset)`: arrays, a numeric matrix and a response
  of numbers or labels

`weights` and `offset` are column names or arrays (binomial weights are
trials). Factor levels are kept for `predict`; a new level there is an
error. However given, a binomial response of strings is a factor whose
first level (sorted, as R's) is failure (0); booleans are false 0, true 1;
with `multiclass` and three or more classes, the classes in sorted order,
the first the multinomial reference.

##### Parameters

###### formula

`string`

R formula, `'y ~ x1 + x2 + (1 | g)'`

###### data

`any`[] \| \{ `objects`: () => `any`[]; \}

Array of row objects, or an Arquero table

###### options?

###### offset?

`string` \| `number`[]

###### weights?

`string` \| `number`[]

##### Returns

`GLM`

##### Overrides

`Estimator.fit`

#### Call Signature

> **fit**(`spec`): `GLM`

Defined in: [stats/estimators/GLM.js:246](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L246)

##### Parameters

###### spec

###### data

`any`[] \| \{ `objects`: () => `any`[]; \}

###### formula?

`string`

###### groups?

`string`

###### offset?

`string` \| `number`[]

###### weights?

`string` \| `number`[]

###### X?

`string`[]

###### y?

`string` \| `string`[]

##### Returns

`GLM`

##### Overrides

`Estimator.fit`

#### Call Signature

> **fit**(`X`, `y`, `weights?`, `offset?`): `GLM`

Defined in: [stats/estimators/GLM.js:252](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L252)

##### Parameters

###### X

`number`[][]

Predictors, one row per observation (no intercept column)

###### y

`number`[] \| `string`[] \| `boolean`[]

Response: numbers, or labels (binomial)

###### weights?

`number`[]

###### offset?

`number`[]

##### Returns

`GLM`

##### Overrides

`Estimator.fit`

***

### getMemoryUsage()

> **getMemoryUsage**(): `string`

Defined in: [core/estimators/estimator.js:109](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L109)

Get memory usage in human-readable format

#### Returns

`string`

Memory usage string (e.g., "2.3 MB" or "145 KB")

#### Inherited from

`Estimator.getMemoryUsage`

***

### getParams()

> **getParams**(): `any`

Defined in: [core/estimators/estimator.js:306](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L306)

Get a shallow copy of parameters.

#### Returns

`any`

#### Inherited from

`Estimator.getParams`

***

### getState()

> **getState**(): `any`

Defined in: [core/estimators/estimator.js:77](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L77)

Get comprehensive model state

#### Returns

`any`

State information including fitted status, memory estimate, warnings

#### Inherited from

`Estimator.getState`

***

### getWarnings()

> **getWarnings**(): `any`[]

Defined in: [core/estimators/estimator.js:136](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L136)

Get all warnings

#### Returns

`any`[]

Array of warning objects

#### Inherited from

`Estimator.getWarnings`

***

### getWarningsByType()

> **getWarningsByType**(`type`): `any`[]

Defined in: [core/estimators/estimator.js:160](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L160)

Get warnings of a specific type

#### Parameters

##### type

`string`

Warning type

#### Returns

`any`[]

Filtered warnings

#### Inherited from

`Estimator.getWarningsByType`

***

### hasWarnings()

> **hasWarnings**(): `boolean`

Defined in: [core/estimators/estimator.js:144](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L144)

Check if model has warnings

#### Returns

`boolean`

#### Inherited from

`Estimator.hasWarnings`

***

### influence()

> **influence**(): `object`

Defined in: [stats/estimators/GLM.js:1543](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1543)

Influence of each row of a fixed-effects single-response fit, as R's
`influence()` of a glm and the panel 5 of `plot.lm`: `hat`, the leverages
`W_i x_i' (X'WX)^-1 x_i` of the final IRLS weights (R's `hatvalues()`);
`rstandard`, deviance residuals over `sqrt(phi (1 - h))` (R's
`rstandard()`); `rstandardPearson`, the same from the Pearson residuals
(`rstandard(type = 'pearson')`); `cooksDistance`,
`(r_P / (1 - h))^2 h / (phi p)` (R's `cooks.distance()`), with `phi` the
dispersion and `p` the number of coefficients. A ridge penalty is left
out of `X'WX`. Needs `keepFittedValues` (the default).

#### Returns

`object`

One value per row of the fit

##### cooksDistance

> **cooksDistance**: `number`[]

##### hat

> **hat**: `number`[]

##### rstandard

> **rstandard**: `number`[]

##### rstandardPearson

> **rstandardPearson**: `number`[]

***

### isFitted()

> **isFitted**(): `boolean`

Defined in: [core/estimators/estimator.js:48](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L48)

Check if model is fitted

#### Returns

`boolean`

#### Inherited from

`Estimator.isFitted`

***

### predict()

> **predict**(`X`, `options?`): `any`[]

Defined in: [stats/estimators/GLM.js:1321](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1321)

Predict for new data: one value per input row, `NaN` where a predictor is
missing (`{ data, naOmit: true }` drops those rows instead).

After a formula or column-name fit, pass the table as `{ data }`; after an
array fit, a numeric matrix. A mixed model uses the random effects when
the table has the grouping columns (unknown levels get zero), else
predicts at the population level.

#### Parameters

##### X

`number`[][] \| \{ `data`: `any`[] \| \{ `objects`: () => `any`[]; \}; `naOmit?`: `boolean`; `offset?`: `string` \| `number`[]; `X?`: `string`[]; \}

##### options?

###### allowNewGroups?

`boolean`

Mixed models: zero random effect for an unknown group, else throw

###### interval?

`boolean` \| `"confidence"` \| `"prediction"`

Fixed-effects single-response GLM: return
  `{ fit, lower, upper }`. `true` or `'confidence'`: Wald intervals for the mean; gaussian identity with an
  estimated dispersion as R's `predict.lm(interval = 'confidence')` (t on the residual df), other fits with
  normal quantiles on the link scale from R's `predict.glm(se.fit = TRUE)` standard errors, mapped through the
  inverse link. `'prediction'`: gaussian identity only, as `predict.lm(interval = 'prediction')`, new rows at
  weight 1

###### level?

`number`

Confidence level of `interval`

###### random?

`boolean`

Mixed models: `false` predicts at the population level

###### type?

`"response"` \| `"link"` \| `"class"` \| `"proba"`

Mean (probability for binomial), linear
  predictor, or for multiclass models the class label (their default) or `{ class: probability }` objects

#### Returns

`any`[]

Numbers, `{ fit, lower, upper }`, class labels or probability objects

#### Overrides

`Estimator.predict`

***

### pvalues()

> **pvalues**(): `number`[]

Defined in: [stats/estimators/GLM.js:1517](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1517)

Two-sided p-values of the coefficients, as the last column of R's
`summary.glm`: t tests on the residual df where the dispersion is
estimated, z tests where it is fixed. Mixed models: Wald z tests, as
lme4's `summary()` of a `glmer` fit; for `lmer` fits lme4 gives none, and
these treat the t values as normal (interpret with caution).

#### Returns

`number`[]

P-values for each coefficient

***

### save()

> **save**(): `string`

Defined in: [core/estimators/estimator.js:375](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L375)

Save model to JSON string

#### Returns

`string`

JSON representation of the model

#### Inherited from

`Estimator.save`

***

### score()

> **score**(`yTrue`, `yPred?`, ...`args`): `number`

Defined in: [stats/estimators/GLM.js:2154](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L2154)

R² for the continuous families, accuracy (0.5 threshold) for binomial
and multiclass: `score({ data })` on a table, or `score(yTrue, yPred)`.

#### Parameters

##### yTrue

`any`

Table `{ data }`, or observed values

##### yPred?

`any`

Predictions, with observed values

##### args

...`any`[]

#### Returns

`number`

***

### setParams()

> **setParams**(`params?`): `GLM`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`GLM`

#### Inherited from

`Estimator.setParams`

***

### summary()

> **summary**(`options?`): `string`

Defined in: [stats/estimators/GLM.js:1467](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L1467)

The fit as text, laid out as R's `summary()`: coefficients with standard
errors, test statistics, p-values and confidence intervals, deviance,
AIC, BIC; mixed models as lme4's (random-effect variances, REML
criterion, logLik): `lmer` fits with t values and no p-values, `glmer`
fits with z values and Wald p-values (`Pr(>|z|)`).

As R's `summary.glm`, the tests are t tests on the residual df where the
dispersion is estimated (gaussian, gamma, inverse gaussian, negative
binomial) and z tests where it is fixed (binomial, poisson, or the
`dispersion` option set). The interval column is Wald with the same
distribution, so it excludes zero exactly when p < alpha, and its header
names it: `95% CI (t, 57 df)` (for a gaussian identity fit, R's
`confint()` of the same model fitted by `lm()`) or `95% CI (z)` (R's
`confint.default()`). `confint()` always gives `confint.default()`, normal
quantiles. Mixed models: `confint()`, `95% CI (z)`, as lme4's
`confint(method = 'Wald')`.

#### Parameters

##### options?

###### alpha?

`number`

Significance level of the intervals; defaults to the `alpha` option

#### Returns

`string`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [stats/estimators/GLM.js:2221](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L2221)

The fitted model as a plain object, for `JSON.stringify`; `GLM.fromJSON` restores it.

#### Returns

`any`

#### Overrides

`Estimator.toJSON`

***

### transform()

> **transform**(): `void`

Defined in: [core/estimators/estimator.js:477](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L477)

Transform should be implemented by transformers.

#### Returns

`void`

#### Inherited from

`Estimator.transform`

***

### \_fromParams()

> `protected` `static` **\_fromParams**(`params`): `Estimator`

Defined in: [core/estimators/estimator.js:367](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L367)

A new instance from saved parameters, for `fromJSON`; classes whose
constructor takes other arguments override it.

#### Parameters

##### params

`any`

#### Returns

`Estimator`

#### Inherited from

`Estimator._fromParams`

***

### fromJSON()

> `static` **fromJSON**(`obj`): `GLM`

Defined in: [stats/estimators/GLM.js:2254](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/estimators/GLM.js#L2254)

A GLM from `toJSON()`'s object.

#### Parameters

##### obj

`any`

#### Returns

`GLM`

#### Overrides

`Estimator.fromJSON`

***

### load()

> `static` **load**(`jsonString`): `Estimator`

Defined in: [core/estimators/estimator.js:392](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L392)

Load model from JSON string

#### Parameters

##### jsonString

`string`

JSON representation

#### Returns

`Estimator`

Reconstructed estimator instance

#### Inherited from

`Estimator.load`
