---
title: "RandomForestClassifier"
---

Defined in: [ml/estimators/RandomForest.js:499](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L499)

Random forest classifier: bootstrapped CART trees (Gini); `predictProba`
averages the trees' leaf class shares and `predict` takes its most
probable class (the first of `classes_` on a tie), as scikit-learn's.

Fit on arrays, `fit(X, y, sampleWeight)`, or on a table (an array of row
objects, or an Arquero table), `fit({ X: ['x1', 'x2'], y: 'label', data })`;
`predict({ data })` then reads the same columns. String labels come back as
strings. After `fit`: `featureImportances`, `classes_`, `oobScore`.

## Example

```ts
const rows = [
  { bill: 39.1, flipper: 181, species: 'Adelie' }, { bill: 39.5, flipper: 186, species: 'Adelie' },
  { bill: 40.3, flipper: 195, species: 'Adelie' }, { bill: 46.1, flipper: 211, species: 'Gentoo' },
  { bill: 50.0, flipper: 230, species: 'Gentoo' }, { bill: 48.7, flipper: 210, species: 'Gentoo' },
];
const rf = new ml.RandomForestClassifier({ nEstimators: 100, seed: 1 });
rf.fit({ X: ['bill', 'flipper'], y: 'species', data: rows });
rf.predict({ data: [{ bill: 38, flipper: 185 }, { bill: 49, flipper: 220 }] }); // ['Adelie', 'Gentoo']
rf.featureImportances; // [0.61, 0.39]
```

## Extends

- `Classifier`

## Constructors

### Constructor

> **new RandomForestClassifier**(`opts?`): `RandomForestClassifier`

Defined in: [ml/estimators/RandomForest.js:514](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L514)

#### Parameters

##### opts?

###### classWeight?

`"balanced"` \| \{ \}

Class weights in the bootstrap draws,
  keyed by class label

###### maxDepth?

`number`

###### maxFeatures?

`number`

Features drawn per split; null: floor(sqrt(p))

###### maxSamples?

`number`

Bootstrap sample size (null: n)

###### minImpurityDecrease?

`number`

Smallest impurity decrease for a split

###### minSamplesSplit?

`number`

Smallest node that is split

###### nEstimators?

`number`

Number of trees

###### oobScore?

`boolean`

Compute the out-of-bag score (`oobScore` getter)

###### seed?

`number`

Seed; `null` uses `Math.random`

###### warmStart?

`boolean`

Keep the trees of the previous fit and add up to `nEstimators`

#### Returns

`RandomForestClassifier`

#### Overrides

`Classifier.constructor`

## Properties

### \_state

> **\_state**: `object`

Defined in: [core/estimators/estimator.js:39](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L39)

#### Inherited from

`Classifier._state`

***

### \_warnings

> **\_warnings**: `any`[]

Defined in: [core/estimators/estimator.js:41](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L41)

#### Inherited from

`Classifier._warnings`

***

### classes\_

> **classes\_**: `any`

Defined in: [core/estimators/estimator.js:561](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L561)

#### Inherited from

`Classifier.classes_`

***

### fitted

> **fitted**: `boolean`

Defined in: [core/estimators/estimator.js:37](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L37)

#### Inherited from

`Classifier.fitted`

***

### forest

> **forest**: `RandomForestBase`

Defined in: [ml/estimators/RandomForest.js:516](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L516)

***

### labelEncoder\_

> **labelEncoder\_**: `any`

Defined in: [core/estimators/estimator.js:560](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L560)

#### Inherited from

`Classifier.labelEncoder_`

***

### params

> **params**: `any`

Defined in: [core/estimators/estimator.js:36](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L36)

#### Inherited from

`Classifier.params`

## Accessors

### featureImportances

#### Get Signature

> **get** **featureImportances**(): `any`[] \| `number`[]

Defined in: [ml/estimators/RandomForest.js:620](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L620)

Mean decrease in impurity of each feature, summing to 1.

##### Returns

`any`[] \| `number`[]

***

### oobScore

#### Get Signature

> **get** **oobScore**(): `number`

Defined in: [ml/estimators/RandomForest.js:627](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L627)

Out-of-bag accuracy; needs `oobScore: true`, else throws.

##### Returns

`number`

## Methods

### \_accuracy()

> **\_accuracy**(`yTrue`, `yPred`): `number`

Defined in: [core/estimators/estimator.js:701](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L701)

#### Parameters

##### yTrue

`any`

##### yPred

`any`

#### Returns

`number`

#### Inherited from

`Classifier._accuracy`

***

### \_decodeLabels()

> **\_decodeLabels**(`predictions`): `any`[]

Defined in: [core/estimators/estimator.js:661](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L661)

Decode numeric predictions to original labels

#### Parameters

##### predictions

`any`[]

Numeric predictions or label strings

#### Returns

`any`[]

Decoded labels (or original if no encoder)

#### Inherited from

`Classifier._decodeLabels`

***

### \_extractLabelEncoder()

> **\_extractLabelEncoder**(`prepared`): `boolean`

Defined in: [core/estimators/estimator.js:587](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L587)

Extract and store label encoder from prepared data

#### Parameters

##### prepared

`any`

Result from prepareXY/prepareDataset

#### Returns

`boolean`

True if encoder was found and stored

#### Inherited from

`Classifier._extractLabelEncoder`

***

### \_getClasses()

> **\_getClasses**(`preparedY`, `onlyPresentClasses?`): `any`

Defined in: [core/estimators/estimator.js:609](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L609)

Get unique classes from labels (encoded or raw)
If labelEncoder exists, preparedY is assumed to be numeric indices [0, 1, 2, ...]
Otherwise, creates classes from unique values in preparedY

#### Parameters

##### preparedY

`any`[]

Label array (numeric if encoded, or raw labels)

##### onlyPresentClasses?

`boolean` = `true`

If true, only return classes present in preparedY

#### Returns

`any`

{ numericY, classes }

#### Inherited from

`Classifier._getClasses`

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

`Classifier._prepareArgsForFit`

***

### \_repr\_html\_()

> **\_repr\_html\_**(): `string`

Defined in: [core/estimators/estimator.js:213](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L213)

Observable/Jupyter HTML representation

#### Returns

`string`

HTML representation

#### Inherited from

`Classifier._repr_html_`

***

### apply()

> **apply**(`X`): `any`[][]

Defined in: [ml/estimators/RandomForest.js:634](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L634)

Leaf index of each row in each tree (rows × trees).

#### Parameters

##### X

`any`

#### Returns

`any`[][]

***

### clearWarnings()

> **clearWarnings**(): `void`

Defined in: [core/estimators/estimator.js:151](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L151)

Clear all warnings

#### Returns

`void`

#### Inherited from

`Classifier.clearWarnings`

***

### decisionPath()

> **decisionPath**(`X`): `any`[][][]

Defined in: [ml/estimators/RandomForest.js:641](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L641)

Nodes each row passes through, per tree.

#### Parameters

##### X

`any`

#### Returns

`any`[][][]

***

### fit()

> **fit**(`X`, `y?`, `sampleWeight?`): `RandomForestClassifier`

Defined in: [ml/estimators/RandomForest.js:526](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L526)

Fit the classifier on training data.

#### Parameters

##### X

`any`

Feature matrix (n samples × p features), or `{ X, y, data }`

##### y?

`number`[] \| `string`[]

Class labels

##### sampleWeight?

`number`[] = `null`

Per-sample weights of the bootstrap draws

#### Returns

`RandomForestClassifier`

The fitted estimator (for chaining)

#### Overrides

`Classifier.fit`

***

### getMemoryUsage()

> **getMemoryUsage**(): `string`

Defined in: [core/estimators/estimator.js:109](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L109)

Get memory usage in human-readable format

#### Returns

`string`

Memory usage string (e.g., "2.3 MB" or "145 KB")

#### Inherited from

`Classifier.getMemoryUsage`

***

### getParams()

> **getParams**(): `any`

Defined in: [core/estimators/estimator.js:306](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L306)

Get a shallow copy of parameters.

#### Returns

`any`

#### Inherited from

`Classifier.getParams`

***

### getState()

> **getState**(): `any`

Defined in: [core/estimators/estimator.js:77](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L77)

Get comprehensive model state

#### Returns

`any`

State information including fitted status, memory estimate, warnings

#### Inherited from

`Classifier.getState`

***

### getWarnings()

> **getWarnings**(): `any`[]

Defined in: [core/estimators/estimator.js:136](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L136)

Get all warnings

#### Returns

`any`[]

Array of warning objects

#### Inherited from

`Classifier.getWarnings`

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

`Classifier.getWarningsByType`

***

### hasWarnings()

> **hasWarnings**(): `boolean`

Defined in: [core/estimators/estimator.js:144](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L144)

Check if model has warnings

#### Returns

`boolean`

#### Inherited from

`Classifier.hasWarnings`

***

### isFitted()

> **isFitted**(): `boolean`

Defined in: [core/estimators/estimator.js:48](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L48)

Check if model is fitted

#### Returns

`boolean`

#### Inherited from

`Classifier.isFitted`

***

### predict()

> **predict**(`X`): `number`[] \| `string`[]

Defined in: [ml/estimators/RandomForest.js:568](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L568)

Predict class labels for samples in X: the class of highest
`predictProba` (the first in `classes_` order on a tie), as
scikit-learn's RandomForestClassifier, so the two always agree.

#### Parameters

##### X

`any`

Feature matrix, or `{ data }`

#### Returns

`number`[] \| `string`[]

Predicted class labels

#### Overrides

`Classifier.predict`

***

### predictProba()

> **predictProba**(`X`): `object`[]

Defined in: [ml/estimators/RandomForest.js:583](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/RandomForest.js#L583)

Class probabilities: the trees' leaf distributions, averaged.

#### Parameters

##### X

`any`

Feature matrix, or `{ data }`

#### Returns

`object`[]

One object per row, keyed by class label in `classes_` order

#### Overrides

`Classifier.predictProba`

***

### save()

> **save**(): `string`

Defined in: [core/estimators/estimator.js:375](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L375)

Save model to JSON string

#### Returns

`string`

JSON representation of the model

#### Inherited from

`Classifier.save`

***

### score()

> **score**(`yTrueOrOpts`, `yPred`, `_opts?`, ...`args?`): `number`

Defined in: [core/estimators/estimator.js:677](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L677)

Default accuracy scoring:
 - score(yTrue, yPred)
 - or score({ X, y, data }) which predicts internally

#### Parameters

##### yTrueOrOpts

`any`

##### yPred

`any`

##### \_opts?

##### args?

...`any`[] = `{}`

#### Returns

`number`

#### Inherited from

`Classifier.score`

***

### setParams()

> **setParams**(`params?`): `RandomForestClassifier`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`RandomForestClassifier`

#### Inherited from

`Classifier.setParams`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [core/estimators/estimator.js:320](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L320)

The estimator, fitted or not, as a plain object for `JSON.stringify`;
the class's `fromJSON` restores it, predicting as before. Every field is
saved (nested estimators, trees and encoders included), as are numbers
JSON cannot hold (NaN, ±Infinity). A parameter that is a function (a
custom metric or criterion) cannot be saved and throws; `random`, used
only when fitting, is left out. Subclasses with their own format override
this and `fromJSON`.

#### Returns

`any`

#### Inherited from

`Classifier.toJSON`

***

### transform()

> **transform**(): `void`

Defined in: [core/estimators/estimator.js:477](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L477)

Transform should be implemented by transformers.

#### Returns

`void`

#### Inherited from

`Classifier.transform`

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

`Classifier._fromParams`

***

### fromJSON()

> `static` **fromJSON**(`obj?`): `Estimator`

Defined in: [core/estimators/estimator.js:347](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L347)

An estimator from `toJSON()`'s object: built with its parameters, then
given the saved fields. (An object from an older version, with `state`
instead of `fields`, restores the parameters and that state only.)

#### Parameters

##### obj?

`any` = `{}`

#### Returns

`Estimator`

#### Inherited from

`Classifier.fromJSON`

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

`Classifier.load`
