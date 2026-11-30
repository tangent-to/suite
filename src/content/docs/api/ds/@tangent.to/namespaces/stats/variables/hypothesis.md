---
title: "hypothesis"
---

> `const` **hypothesis**: `object`

Defined in: [stats/index.js:124](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/stats/index.js#L124)

Hypothesis tests as plain functions, each returning its result object
(the estimator classes, such as `OneSampleTTest`, wrap them).

`alternative` is `'two-sided'` (default), `'less'` or `'greater'`. Results:
one-sample and paired t `{ statistic, pValue, df, mean, se, alternative }`
(paired: on sample1 - sample2); two-sample t, pooled variances
`{ statistic, pValue, df, mean1, mean2, pooledSE, alternative }`;
chi-square goodness of fit and Kruskal-Wallis `{ statistic, pValue, df }`;
ANOVA `{ statistic, pValue, dfBetween, dfWithin, MSbetween, MSwithin }`;
Mann-Whitney (normal approximation) `{ statistic, pValue, alternative, U1,
U2 }`; Tukey HSD (groups as an array or an object of named groups)
`{ comparisons: [{ groups, groupLabels, diff, lowerCI, upperCI, pValue,
significant }], groupMeans, groupNames, MSwithin, dfWithin, alpha }`.

## Type Declaration

### chiSquareTest

> **chiSquareTest**: (`observed`, `expected`) => `any`

#### Parameters

##### observed

`number`[]

##### expected

`number`[]

#### Returns

`any`

### kruskalWallis

> **kruskalWallis**: (`groups`) => `any`

#### Parameters

##### groups

`number`[][]

#### Returns

`any`

### mannWhitneyU

> **mannWhitneyU**: (`sample1`, `sample2`, `options?`) => `any`

#### Parameters

##### sample1

`number`[]

##### sample2

`number`[]

##### options?

###### alternative?

`string`

#### Returns

`any`

### oneSampleTTest

> **oneSampleTTest**: (`sample`, `options?`) => `any`

#### Parameters

##### sample

`number`[]

##### options?

###### alternative?

`string`

###### mu?

`number`

#### Returns

`any`

### oneWayAnova

> **oneWayAnova**: (`groups`) => `any`

#### Parameters

##### groups

`number`[][]

#### Returns

`any`

### pairedTTest

> **pairedTTest**: (`sample1`, `sample2`, `options?`) => `any`

#### Parameters

##### sample1

`number`[]

##### sample2

`number`[]

##### options?

###### alternative?

`string`

###### mu?

`number`

#### Returns

`any`

### tukeyHSD

> **tukeyHSD**: (`groups`, `options?`) => `any`

#### Parameters

##### groups

`number`[][] \| `Record`\<`string`, `number`[]\>

##### options?

###### alpha?

`number`

#### Returns

`any`

### twoSampleTTest

> **twoSampleTTest**: (`sample1`, `sample2`, `options?`) => `any`

#### Parameters

##### sample1

`number`[]

##### sample2

`number`[]

##### options?

###### alternative?

`string`

#### Returns

`any`

## Example

```ts
stats.hypothesis.twoSampleTTest([1, 2, 3], [4, 5, 7]).pValue; // 0.0341
```
