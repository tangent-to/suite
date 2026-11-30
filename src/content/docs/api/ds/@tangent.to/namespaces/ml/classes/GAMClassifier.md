---
title: "GAMClassifier"
---

Defined in: [ml/estimators/GAM.js:455](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L455)

Generalized additive classifier: binomial (logit) for two classes, as
mgcv's `gam(..., family = binomial)`, and mgcv's multinomial logit
`multinom(K - 1)` for more, the first of the sorted classes as reference.
Smoothing parameters by UBRE ('GCV') or Laplace REML; mgcv fits multinom by
REML only, and so does ds.

## Extends

- `Classifier`

## Constructors

### Constructor

> **new GAMClassifier**(`opts?`): `GAMClassifier`

Defined in: [ml/estimators/GAM.js:460](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L460)

#### Parameters

##### opts?

The options of `GAMRegressor`; with more than
  two classes, `lambda` may also give one value per smooth and class

###### basis?

`"cr"` \| `"ps"` \| `"bs"` \| (`"cr"` \| `"ps"` \| `"bs"`)[]

###### knotPlacement?

`"quantile"` \| `"uniform"`

###### lambda?

`number` \| `number`[]

###### linear?

(`string` \| `number`)[]

###### maxIter?

`number`

###### nSplines?

`number` \| `number`[]

###### penaltyOrder?

`number`

###### smoothMethod?

`"GCV"` \| `"REML"`

#### Returns

`GAMClassifier`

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

### gam

> **gam**: `GAMBase`

Defined in: [ml/estimators/GAM.js:462](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L462)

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

### \_linearPredictors()

> **\_linearPredictors**(`X`): `any`[]

Defined in: [ml/estimators/GAM.js:536](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L536)

#### Parameters

##### X

`any`

#### Returns

`any`[]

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

### clearWarnings()

> **clearWarnings**(): `void`

Defined in: [core/estimators/estimator.js:151](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L151)

Clear all warnings

#### Returns

`void`

#### Inherited from

`Classifier.clearWarnings`

***

### fit()

> **fit**(`X`, `y?`): `GAMClassifier`

Defined in: [ml/estimators/GAM.js:476](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L476)

Fit the additive classification model: binomial (logit link) for two
classes, as mgcv's `gam(..., family = binomial)`; for K > 2 classes the
multinomial logit of mgcv's `multinom(K - 1)` with the first class as
reference, every smooth repeated in each of the K - 1 linear predictors.

#### Parameters

##### X

`number`[][] \| \{ `data`: `any`[] \| \{ `objects`: () => `any`[]; \}; `X`: `string`[]; `y`: `string`; \}

Feature
  matrix, or a table with feature and label column names

##### y?

(`string` \| `number`)[] = `null`

Class labels, with a matrix

#### Returns

`GAMClassifier`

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

> **predict**(`X`): (`string` \| `number`)[]

Defined in: [ml/estimators/GAM.js:570](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L570)

The most probable class of each row.

#### Parameters

##### X

`number`[][] \| \{ `data`: `any`[] \| \{ `objects`: () => `any`[]; \}; `X?`: `string`[]; \}

Feature matrix,
  or `{ data }` (the fit's columns; incomplete rows dropped)

#### Returns

(`string` \| `number`)[]

#### Overrides

`Classifier.predict`

***

### predictProba()

> **predictProba**(`X`): `object`[]

Defined in: [ml/estimators/GAM.js:546](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L546)

Class probabilities for each row.

#### Parameters

##### X

`number`[][] \| \{ `data`: `any`[] \| \{ `objects`: () => `any`[]; \}; `X?`: `string`[]; \}

As `predict`

#### Returns

`object`[]

One `{ [class]: probability }` per row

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

> **setParams**(`params?`): `GAMClassifier`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`GAMClassifier`

#### Inherited from

`Classifier.setParams`

***

### summary()

> **summary**(): `any`

Defined in: [ml/estimators/GAM.js:593](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/estimators/GAM.js#L593)

Summary as mgcv's summary.gam for a binomial (or multinom) fit:
parametric coefficients with z tests, smooth terms with edf, Ref.df,
Chi.sq and p-value, deviance explained, plus training accuracy.

#### Returns

`any`

{ parametricTerms, smoothTerms, sp, criterion, adjRSquared,
  devExplained, deviance, edf, trainingAccuracy, perClassAccuracy, n, ... }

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
