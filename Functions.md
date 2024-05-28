## Abs
*Arity: 1*

Given a Number, return the absolute value of the number.
- Character -> convert to Number
- List -> map over elements

## All?

*Arity: 1*

Given a List, return 1 if all elements are truthy, 0 otherwise.
- Scalar -> convert to singleton List

**Caution:** An infinite list will loop forever without returning a value if all its elements are truthy.

**Alias:** All

## Any?
*Arity: 1*

Given a List, return 1 if at least one element is truthy, 0 otherwise.
- Scalar -> convert to singleton List

**Caution:** An infinite list will loop forever without returning a value if all its elements are falsey.

**Alias:** Any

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
- The depth of an empty List is 1.
- The depth of a nonempty List is 1 plus the maximum of the depths of its elements.

**Caution:** An infinite list (or a list that contains any infinite lists) will loop forever without returning a value. See [UniformDepth](#uniformdepth) for a similar function that works on infinite lists.

## Double
*Arity: 1*

Given a Number, return that number times two.
- Character -> convert to Number
- List -> map over elements

## Drop

## Equal

## Falsey?

See [Not](#not).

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
*Arity: 1*

Given a String, convert to a list of lines by removing a trailing newline (if present) and splitting on newlines. Given a List of Strings, join on newlines and add a trailing newline.
- List of anything else -> convert each element to String
- Number -> convert to String
- Character -> convert to single-character String

## Minus

## Mod

## Mod2

See [Parity](#parity).

## Neg
*Arity: 1*

Given a Number, return the number negated.
- Character -> convert to Number
- List -> map over elements

## Negative?
*Arity: 1*

Given a Number, return 1 if it is less than zero, 0 otherwise.
- Character -> convert to Number
- List -> map over elements

**Alias:** Negative

## Not
*Arity: 1*

Given any value, return 1 if it is falsey, 0 otherwise.

See also [Zero](#zero), which is equivalent on Scalars but maps over Lists.

**Aliases:** Falsey?, Falsey

## NotEqual

## NotSame

## Nub
*Arity: 1*

Given a List, return a list containing its unique elements. Preserves order.
- Scalar -> convert to singleton List

**Aliases:** Unique, Uniquify

## Odd?

See [Parity](#parity).

## Pair

## Parity
*Arity: 1*

Given a Number, return 1 if it is odd, 0 if it is even.
- Character -> convert to Number
- List -> map over elements

**Aliases:** Mod2, Odd?, Odd

## Partition

## Plus

## Positive?
*Arity: 1*

Given a Number, return 1 if it is greater than zero, 0 otherwise.
- Character -> convert to Number
- List -> map over elements

**Alias:** Positive

## Pow

## Prefixes

See [Inits](#inits).

## Product
*Arity: 1*

Given a List of Numbers, return its product.
- Nested List -> flatten
- List containing Characters -> convert to Numbers
- Scalar -> convert to singleton List

**Caution:** An infinite list will loop forever without returning a value.

## Quartet

## Range

## Read
*Arity: 1*

Given a String, return the value when it is parsed as a literal (opposite of [Show](#show)).
- Other values -> convert to String (note that this makes Read a no-op for Numbers and non-string Lists, but *not* a no-op for Characters)

**Caution:** A string that does not represent a literal value will crash the program.

## Repeat

## Reverse
*Arity: 1*

Given a List, return its reverse.
- Scalar -> convert to singleton List

**Caution:** An infinite list will loop forever without returning a value.

## Rotate

## Same

## Show
*Arity: 1*

Given a value, return a String that represents its type and contents (opposite of [Read](#read)):
- A Number is shown as its digits; negative numbers have a leading minus sign.
- A Character is shown wrapped in single quotes. Some characters use escape syntax; see [the Haskell docs](https://hackage.haskell.org/package/base-4.20.0.0/docs/Prelude.html#t:Char) for details.
- A String (List of Characters) is shown wrapped in double quotes. Characters use the same escape syntax as above.
- All other Lists are shown wrapped in square brackets, with each element recursively shown and separated by commas.

## Sign
*Arity: 1*

Given a Number, return 1 if it is greater than zero, -1 if it is less than zero, or 0 if it is zero.
- Character -> convert to Number
- List -> map over elements

## Sort
*Arity: 1*

Given a List, return the elements sorted. Characters sort before Numbers, which sort before Lists; Lists are compared to each other lexicographically.
- Scalar -> convert to singleton List

**Caution:** An infinite list will loop forever without returning a value.

## Square
*Arity: 1*

Given a Number, return its product with itself.
- Character -> convert to Number
- List -> map over elements

## Stringify
*Arity: 1*

Given a value, return a String that represents its contents:
- A Number is passed to [Show](#show).
- A Character is converted to a single-character string.
- A String is left unchanged.
- Any other List is passed to [Show](#show).

## Suffixes

See [Tails](#tails).

## Sum
*Arity: 1*

Given a List of Numbers, return its sum.
- Nested List -> flatten
- List containing Characters -> convert to Numbers
- Scalar -> convert to singleton List

**Caution:** An infinite list will loop forever without returning a value.

## Tail
*Arity: 1*

Given a List, return a list containing all but its first element. If the argument is empty, return an empty list.
- Scalar -> convert to singleton List

## Tails
*Arity: 1*

Given a List, return a list of all its suffixes from longest (the full list) to shortest (empty).
- Scalar -> convert to singleton List

**Alias:** Suffixes

## Take

## TakeCycle

## Times

## ToBase

## Trio

## TruthyIndices
*Arity: 1*

Given a List, return a list of the indices of truthy values in that list.
- Scalar -> convert to singleton List

## UniformDepth
*Arity: 1*

Given a value, return its depth, assuming that the depth is uniform:
- The depth of a Scalar is 0.
- The depth of an empty List is 1.
- The depth of a nonempty List is 1 plus the depth of its first element.

See also [Depth](#depth), which works on non-uniformly nested lists but does not work on infinite lists.

## Unique

See [Nub](#nub).

## Windows

## Wrap
*Arity: 1*

Given a value, wrap it in a singleton list.

## Zero?
*Arity: 1*

Given a Number, return 1 if it is equal to zero, 0 otherwise.
- Character -> convert to Number
- List -> map over elements

**Alias:** Zero
