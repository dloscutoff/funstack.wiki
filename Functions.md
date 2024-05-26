## Abs
*Arity: 1*

Given a Number, return the absolute value of the number.
- Character -> convert to Number
- List -> map over elements

## All

*Arity: 1*

Given a List, return 1 if all elements are truthy, 0 otherwise.
- Scalar -> convert to singleton List

**Caution:** An infinite list will loop forever without returning a value if all its elements are truthy.

**Alias:** All?

## Any
*Arity: 1*

Given a List, return 1 if at least one element is truthy, 0 otherwise.
- Scalar -> convert to singleton List

**Caution:** An infinite list will loop forever without returning a value if all its elements are falsey.

**Alias:** Any?

## At

## AtCycle

## Chunks

## Compare

## Concat

## Cons

## ConsFalsey
*Arity: 1*

Given a List, return the same list with a falsey value prepended. If the list is nonempty, the value will have the same type as the first element in the list. If the list is empty, the value will be 0.
- Scalar -> convert to singleton List

## Consr

## Const

## Cycle
*Arity: 1*

Given a List, return an infinite list containing the elements of the argument list repeated forever.
- Scalar -> convert to singleton List

## Dec
*Arity: 1*

Given a Number, return that number minus one. Given a Character, return the character whose code is one less (wrapping if necessary).
- List -> map over elements

## Depth
*Arity: 1*

Given a value, return its depth:
- The depth of a Scalar is 0.
- The depth of an empty List is 0.
- The depth of a nonempty List is 1 plus the maximum of the depths of its elements.

**Caution:** An infinite list (or a list that contains any infinite lists) will loop forever without returning a value. Compare [RectDepth](#rectdepth).

## Double
*Arity: 1*

Given a Number, return that number times two.
- Character -> convert to Number
- List -> map over elements

## Drop

## Equal

## Flatten
*Arity: 1*

Given a List, return that list flattened by one level. Works on ragged lists.
- Scalar -> convert to singleton List

## FlattenAll
*Arity: 1*

Given a List, return that list flattened repeatedly until all of its elements are Scalars. Works on ragged lists.
- Scalar -> convert to singleton List

## From0
*Arity: 1*

Given a Number, return a list of integers from 0 up to but not including that number. Given a Character, return a list of characters from character 0 (NUL) up to but not including that character.
- List -> map over elements

## From1
*Arity: 1*

Given a Number, return a list of integers from 1 up to but not including that number. Given a Character, return a list of characters from character 1 (SOH) up to but not including that character.
- List -> map over elements

## FromBase

## Greater

## GreaterEqual

## Halve
*Arity: 1*

Given a Number, return that number divided by two and rounded down.
- Character -> convert to Number
- List -> map over elements

## Head
*Arity: 1*

Given a List, return its first element.
- Scalar -> convert to singleton List

**Caution:** An empty list will crash the interpreter.

## IDiv

## IFrom0
*Arity: 1*

Given a Number, return a list of integers from 0 up to and including that number. Given a Character, return a list of characters from character 0 (NUL) up to and including that character.
- List -> map over elements

## IFrom1
*Arity: 1*

Given a Number, return a list of integers from 1 up to and including that number. Given a Character, return a list of characters from character 1 (SOH) up to and including that character.
- List -> map over elements

## IRange

## Id
*Arity: 1*

Given any value, return it unchanged.

## Inc
*Arity: 1*

Given a Number, return that number plus one. Given a Character, return the character whose code is one greater (wrapping if necessary).
- List -> map over elements

## Indices
*Arity: 1*

Given a List, return a list of the valid indices into that list. Same as [From0](#from0) composed with [Length](#length).
- Scalar -> convert to singleton List

## Init
*Arity: 1*

Given a List, return a list containing all but its last element. If the argument is empty, return an empty list.
- Scalar -> convert to singleton List

## Inits
*Arity: 1*

Given a List, return a list of all its prefixes from shortest (empty) to longest (the full list).
- Scalar -> convert to singleton List

**Alias:** Prefixes

## Interleave

## Last
*Arity: 1*

Given a List, return its last element.
- Scalar -> convert to singleton List

**Caution:** An empty list will crash the interpreter.

## Length
*Arity: 1*

Given a List, return its length.
- Scalar -> convert to String

**Caution:** An infinite list will loop forever without returning a value.

## Less

## LessEqual

## Lines

## Minus

## Mod

## Neg

## Negative

## Not

## NotEqual

## NotSame

## Nub

## Pair

## Parity

## Partition

## Plus

## Positive

## Pow

## Prefixes

See [Inits](#inits).

## Product

## Quartet

## Range

## RectDepth

## Repeat

## Reverse

## Rotate

## Same

## Show

## Sign

## Sort

## Square

## Stringify

## Sum

## Tail

## Tails

## Take

## TakeCycle

## Times

## ToBase

## Trio

## TruthyIndices

## Windows

## Wrap

## Zero
