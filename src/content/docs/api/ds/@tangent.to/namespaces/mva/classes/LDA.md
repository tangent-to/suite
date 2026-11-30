---
title: "LDA"
---

Defined in: [mva/estimators/LDA.js:40](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L40)

Linear discriminant analysis, as scikit-learn's SVD solver: discriminant
axes for ordination and nearest-class-mean classification.

Fit a table with `fit({ X: ['a', 'b'], y: 'species', data })` (rows with a
missing value dropped; string labels are encoded and decoded by `predict`)
or arrays with `fit(X, y)`. After `fit`, `lda.model` holds `scores`
(`{ class, ld1, ld2, ... }` per row), `loadings` (`{ variable, ld1, ... }`),
`eigenvalues`, `classMeans` and `featureNames`; pass it to `plot.ordiplot`.

## Extends

- `Classifier`

## Constructors

### Constructor

> **new LDA**(`params?`): `LDA`

Defined in: [mva/estimators/LDA.js:46](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L46)

#### Parameters

##### params?

###### scale?

`boolean`

Scale the features to unit variance

###### scaling?

`1` \| `2`

Biplot scaling, as `PCA`'s

#### Returns

`LDA`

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

Defined in: [mva/estimators/LDA.js:51](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L51)

#### Inherited from

`Classifier.fitted`

***

### labelEncoder\_

> **labelEncoder\_**: `any`

Defined in: [core/estimators/estimator.js:560](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L560)

#### Inherited from

`Classifier.labelEncoder_`

***

### model

> **model**: `any`

Defined in: [mva/estimators/LDA.js:50](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L50)

***

### params

> **params**: `object`

Defined in: [mva/estimators/LDA.js:49](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L49)

#### scale

> **scale**: `boolean` = `false`

#### scaling

> **scaling**: `number` = `2`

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

> **fit**(`X`, `y?`, `opts?`): `LDA`

Defined in: [mva/estimators/LDA.js:62](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L62)

Fit LDA: `fit({ X: ['a', 'b'], y: 'label', data })` on a table, or `fit(X, y)` on arrays.

#### Parameters

##### X

`number`[][] \| \{ `data`: `any`; `omit_missing?`: `boolean`; `scale?`: `boolean`; `scaling?`: `1` \| `2`; `X`: `string`[]; `y`: `string`; \}

Data matrix (n samples × p features), or `{ X, y, data }`

##### y?

`number`[] \| `string`[]

Class labels, one per sample (positional call form)

##### opts?

The constructor's options, with arrays

###### scale?

`boolean`

###### scaling?

`1` \| `2`

#### Returns

`LDA`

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

### getScores()

> **getScores**(`type?`, `scaled?`): `any`[]

Defined in: [mva/estimators/LDA.js:161](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L161)

Retrieve site or variable scores (scaled or raw).

#### Parameters

##### type?

`"sites"` \| `"samples"` \| `"variables"` \| `"loadings"`

##### scaled?

`boolean` = `true`

#### Returns

`any`[]

`{ class, ld1, ... }` per row, or `{ variable, ld1, ... }` per variable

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

Defined in: [mva/estimators/LDA.js:126](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L126)

Predict class labels for X.

Accepts a numeric array or a declarative object `{ X: cols, data: tableLike }` (columns default to the
fitted ones).
Returns decoded labels if a label encoder is present, otherwise numeric predictions.

#### Parameters

##### X

`any`

Data matrix (n samples × p features), or `{ X: columns, data }`

#### Returns

`number`[] \| `string`[]

Predicted class label for each row

#### Overrides

`Classifier.predict`

***

### predictProba()

> **predictProba**(`_X`): `void`

Defined in: [core/estimators/estimator.js:577](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L577)

Predict probabilities - subclasses should override
Ensures model is fitted before prediction

#### Parameters

##### \_X

`any`

#### Returns

`void`

#### Inherited from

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

> **setParams**(`params?`): `LDA`

Defined in: [core/estimators/estimator.js:297](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/estimators/estimator.js#L297)

Set parameters (mutates instance).

#### Parameters

##### params?

`any` = `{}`

#### Returns

`LDA`

#### Inherited from

`Classifier.setParams`

***

### summary()

> **summary**(): `any`

Defined in: [mva/estimators/LDA.js:141](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L141)

The fit in brief; `classes` are the encoded labels.

#### Returns

`any`

`{ classes, nComponents, eigenvalues, scaling }`

***

### toJSON()

> **toJSON**(): `any`

Defined in: [mva/estimators/LDA.js:188](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L188)

The fitted estimator as a plain object; `LDA.fromJSON` restores it.

#### Returns

`any`

#### Overrides

`Classifier.toJSON`

***

### transform()

> **transform**(`X`): `any`[]

Defined in: [mva/estimators/LDA.js:109](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L109)

Project new data on the discriminant axes.

#### Parameters

##### X

`any`

Data matrix (n samples × p features), columns in the fitted order, or a table
  `{ X: columns, data }` (columns default to the fitted ones)

#### Returns

`any`[]

Discriminant score objects, one per row, keyed by axis (e.g. `ld1`, `ld2`, ...)

#### Overrides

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

> `static` **fromJSON**(`obj?`): `LDA`

Defined in: [mva/estimators/LDA.js:202](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/estimators/LDA.js#L202)

Restore an instance from JSON produced by toJSON().

#### Parameters

##### obj?

`any` = `{}`

#### Returns

`LDA`

#### Overrides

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
