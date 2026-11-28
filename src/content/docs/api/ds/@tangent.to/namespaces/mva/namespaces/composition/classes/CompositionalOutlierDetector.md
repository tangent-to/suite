---
title: "CompositionalOutlierDetector"
---

Defined in: [mva/composition.js:672](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L672)

Detect compositional outliers via the Mahalanobis distance in log-ratio
space, tested as a chi-squared variable (Filzmoser & Hron; Parent & Dafir,
1992).

Each observation's CLR (or ILR) vector is compared to a centroid using the
(pseudo-inverse) covariance; the squared Mahalanobis distance follows a
chi-squared distribution with `D − 1` degrees of freedom under compositional
normality. The centroid and covariance may be estimated from a reference
subpopulation (e.g. a high-yielding group) via `reference`.

## Param

**mat**

Strictly-positive composition.

## Param

**opts**

## Param

**opts.reference**

Boolean mask selecting the rows
  that define the centroid/covariance (default: all rows).

## Param

**opts.alpha**

Significance level for the outlier flag.

## Param

**opts.transform**

Log-ratio coordinates to use.

## Constructors

### Constructor

> **new CompositionalOutlierDetector**(`opts?`): `CompositionalOutlierDetector`

Defined in: [mva/composition.js:678](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L678)

#### Parameters

##### opts?

###### alpha?

`number` = `0.05`

Significance level for the outlier flag.

###### transform?

`"clr"` \| `"ilr"` = `"clr"`

Log-ratio coordinates to use.

#### Returns

`CompositionalOutlierDetector`

## Properties

### alpha

> **alpha**: `number`

Defined in: [mva/composition.js:680](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L680)

***

### center

> **center**: `any`[]

Defined in: [mva/composition.js:702](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L702)

***

### covInverse

> **covInverse**: `any`

Defined in: [mva/composition.js:713](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L713)

***

### df

> **df**: `any`

Defined in: [mva/composition.js:697](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L697)

***

### dim

> **dim**: `any`

Defined in: [mva/composition.js:696](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L696)

***

### fitted

> **fitted**: `boolean`

Defined in: [mva/composition.js:681](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L681)

***

### nParts

> **nParts**: `any`

Defined in: [mva/composition.js:695](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L695)

***

### transform

> **transform**: `"clr"` \| `"ilr"`

Defined in: [mva/composition.js:679](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L679)

## Methods

### distance()

> **distance**(`mat`): `number`[]

Defined in: [mva/composition.js:719](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L719)

Squared Mahalanobis distance in log-ratio space for each row of `mat`.

#### Parameters

##### mat

`any`

#### Returns

`number`[]

***

### fit()

> **fit**(`mat`): `CompositionalOutlierDetector`

Defined in: [mva/composition.js:690](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L690)

Estimate the centroid and (pseudo-inverse) covariance in log-ratio space
from a reference composition - e.g. a healthy / high-yielding subpopulation.

#### Parameters

##### mat

`number`[][]

Strictly-positive reference composition.

#### Returns

`CompositionalOutlierDetector`

this

***

### pValue()

> **pValue**(`mat`): `number`[]

Defined in: [mva/composition.js:736](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L736)

Chi-squared p-value (1 − CDF) for each row's Mahalanobis distance.

#### Parameters

##### mat

`any`

#### Returns

`number`[]

***

### test()

> **test**(`mat`): `object`

Defined in: [mva/composition.js:746](https://github.com/tangent-to/ds/blob/6fbb468362b446f1362dba7fa229fe6353208a0a/src/mva/composition.js#L746)

Test rows for compositional outlyingness against the fitted reference.

#### Parameters

##### mat

`number`[][]

Composition(s) to test (e.g. all
  experimental samples, or external standards to project).

#### Returns

`object`

##### df

> **df**: `number`

##### distances

> **distances**: `number`[]

##### outliers

> **outliers**: `boolean`[]

##### pValues

> **pValues**: `number`[]
