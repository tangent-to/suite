---
title: "Var"
---

Defined in: [tape.js:27](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L27)

A node in the computation graph.

## Constructors

### Constructor

> **new Var**(`value`, `parents?`, `backward?`, `recompute?`, `spec?`, `reads?`): `Var`

Defined in: [tape.js:47](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L47)

#### Parameters

##### value

`Tensor`

forward value

##### parents?

`Var`[] = `[]`

inputs this node was computed from

##### backward?

(`g`) => (`Float64Array`\<`ArrayBufferLike`\> \| ((`into`) => `void`))[]

given the gradient of the root w.r.t. this node's value, return the
  contribution to each parent, in `parents` order. `null` skips a parent
  (e.g. an integer index argument), which is cheaper than allocating a
  zero buffer. A function is an accumulator: it adds its contribution into
  the parent's gradient itself, for an op that touches only a small part
  of a large parent — one time step sliced from a whole sequence batch —
  and should not pay for a dense buffer the size of that parent.

##### recompute?

() => `void`

recompute this node's forward
  value IN PLACE from its parents' current values. Present on every op,
  absent on leaves. `compile()` replays a graph through these; see the
  in-place invariant documented on node.

##### spec?

###### args?

`any`[]

###### list?

`boolean`

###### op

`string`

##### reads?

which
  values the backward closure reads; see node.

###### inputs

`boolean` \| `number`[]

###### self

`boolean`

#### Returns

`Var`

## Properties

### \_backward

> **\_backward**: (`g`) => (`Float64Array`\<`ArrayBufferLike`\> \| ((`into`) => `void`))[]

Defined in: [tape.js:50](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L50)

#### Parameters

##### g

`Float64Array`

#### Returns

(`Float64Array`\<`ArrayBufferLike`\> \| ((`into`) => `void`))[]

***

### \_recompute

> **\_recompute**: () => `void`

Defined in: [tape.js:51](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L51)

#### Returns

`void`

***

### grad

> **grad**: `Float64Array`\<`ArrayBufferLike`\>

Defined in: [tape.js:67](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L67)

***

### parents

> **parents**: `Var`[]

Defined in: [tape.js:49](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L49)

***

### reads

> **reads**: `object`

Defined in: [tape.js:65](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L65)

Which values the backward closure reads: its parents' (`true`, or
their indices) and its own. Null when not declared, which a plan
takes to mean all of them.

#### inputs

> **inputs**: `boolean` \| `number`[]

#### self

> **self**: `boolean`

***

### spec

> **spec**: `object`

Defined in: [tape.js:58](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L58)

How to rebuild this node from its parents: the op's exported name and
its static (non-Var) arguments. What lets a compiled plan be written
out as data and rebuilt elsewhere. Null on a leaf.

#### args?

> `optional` **args?**: `any`[]

#### list?

> `optional` **list?**: `boolean`

#### op

> **op**: `string`

***

### value

> **value**: `Tensor`

Defined in: [tape.js:48](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L48)

## Accessors

### \[VAR\_BRAND\]

#### Get Signature

> **get** **\[VAR\_BRAND\]**(): `boolean`

Defined in: [tape.js:78](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L78)

##### Returns

`boolean`

***

### data

#### Get Signature

> **get** **data**(): `Float64Array`\<`ArrayBufferLike`\>

Defined in: [tape.js:74](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L74)

##### Returns

`Float64Array`\<`ArrayBufferLike`\>

***

### isScalar

#### Get Signature

> **get** **isScalar**(): `boolean`

Defined in: [tape.js:83](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L83)

True for a rank-0 node, the only kind `backward()` can seed on its own.

##### Returns

`boolean`

***

### shape

#### Get Signature

> **get** **shape**(): `number`[]

Defined in: [tape.js:70](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L70)

##### Returns

`number`[]

## Methods

### backward()

> **backward**(`seed?`): `Var`

Defined in: [tape.js:94](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/tape.js#L94)

Accumulate gradients through the graph, from this node backwards.

#### Parameters

##### seed?

`Float64Array`\<`ArrayBufferLike`\> \| `number`[]

gradient of the objective w.r.t.
  this node. Required unless the node is a scalar, where it defaults to 1.

#### Returns

`Var`
