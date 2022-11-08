# Introduction
This class allows the creation and manipulation of sequences of objects.

# constructor
## Arguments
- Does not support empty argument list
- Does not support single argument list
- ElementClass (required): the class of each element of the sequence

# get length
Returns the current length of this sequence.

# get ElementClass
Returns the element class of this sequence.

# get [Symbol.iterator]
Returns an iterator for this sequence.

# function at
Takes an integer value and returns the item at that index, allowing for positive and negative integers. Negative integers count back from the last item in the array.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "index"
- index (required): (Integer) the index of the element to be returned
## Return Value
(this.ElementClass) an element

# function slice
Creates a subsequence.
## Arguments
- Does not support empty argument list
- Does not support single argument list
- start (required): (Integer) index to start the subsequence (inclusive)
- end (required): (Integer) index to end the subsequence (exclusive)
## Return Value
(Sequence) the subsequence

# function isSubsequence
Determines whether a given sequence is a subsequence of this sequence.
## Arguments
- Does not support empty argument list
- Support single argument list: same as "sequence"
- sequence (required): (Sequence) sequence to check against
## Return Value
(Boolean)

# function endsWith
Determines whether this sequence ends with a given sequence.
## Arguments
- Does not support empty argument list
- Support single argument list: same as "sequence"
- sequence (required): (Sequence) sequence to check against
## Return Value
(Boolean)

# function padEnd
Extends this sequence to the given length by appending the given element.
## Arguments
- Does not support empty argument list
- Does not support single argument list
- targetLength (required): (Number) desired final length of the sequence
- padElement (required): (this.ElementClass) element to be appended to reach the desired length
## Return Value
undefined

# function split
Create subsequences by splitting on the given element.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "findSequence"
- findSequence (required): (Sequence) the sequence to be replaced
## Return Value
(Array) an array of Sequences

# function startsWith
Determines whether this sequence ends with a given sequence.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "findSequence"
- findSequence (required): (Sequence) the sequence to be replaced
## Return Value
(Boolean)

# function toString
Converts the sequence to a JavaScript string.
## Arguments
- Supports empty argument list
## Return Value
(String)

# function valueOf
Converts the sequence to a JavaScript string.
## Arguments
- Supports empty argument list
## Return Value
(String)






# function concat
Concatenates sequences together.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "sequences"
- sequences (required): (Array) the sequences to be concatenated
## Return Value
undefined

# function copyWithin
Copies elements from one part of the sequence to the other.
## Arguments
- Does not support empty argument list
- Does not support single argument list
- target (required): (Integer) index to start writing elements to
- start (required): (Integer) index to start reading elements from
- end (required): (Integer) index to stop reading elements from
## Return Value
undefined

# function pop
Remove one element from end of sequence.
## Arguments
- Supports empty argument list
## Return Value
(this.ElementClass) an element

# function push
Add one element to end of sequence.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "element"
- element (required): (this.ElementClass) the element to be appended
## Return Value
undefined

# function reverse
Reverses the sequence in place.
## Arguments
- Supports empty argument list
## Return Value
undefined

# function shift
Remove one element from start of sequence.
## Arguments
- Supports empty argument list
## Return Value
(this.ElementClass) an element

# function splice
Adds and removes elements to the sequence.
## Arguments
- Does not support empty argument list
- Does not support single argument list
- start (required): (Integer) index to start insertion and deletion
- deleteCount (required): (Integer) number of items to delete
- items (required): (Array) items to be inserted
## Return Value
undefined

# function unshift
Add one element to start of sequence.
## Arguments
- Does not support empty argument list
- Does not support single argument list
- elements (required): (Array) elements to prepend
## Return Value
undefined

# function convertToArray
Converts the sequence to an Array. Exists only to support built-in JavaScript functions.
## Arguments
- Supports empty argument list
## Return Value
(Array)

# function padStart
Extends this sequence to the given length by prepending the given element.
## Arguments
- Does not support empty argument list
- Does not support single argument list
- targetLength (required): (Number) desired final length of the sequence
- padElement (required): (this.ElementClass) element to be prepended to reach the desired length
## Return Value
undefined

# function repeat
Repeats this sequence the given number of times.
## Arguments
- Does not support empty argument list
- Does not support single argument list
- count (required): (Number) number of copies to make
## Return Value
undefined

# function replace
Replaces all of one element with another element.
## Arguments
- Does not support empty argument list
- Does not support single argument list
- findSequence (required): (Sequence) the sequence to be replaced
- newSequence (required): (Sequence) the sequence to replace with
## Return Value
undefined

# function replaceAll
## Arguments
## Return Value

# function trim
Shortens the string to the given length, if possible, by removing the given element from the start & end of the sequence.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "trimElement"
- trimElement (required): (this.ElementClass) the element to be trimmed
## Return Value
undefined

# function trimEnd
Shortens the string to the given length, if possible, by removing the given element from the end of the sequence.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "trimElement"
- trimElement (required): (this.ElementClass) the element to be trimmed
## Return Value
undefined

# function trimStart
Shortens the string to the given length, if possible, by removing the given element from the start of the sequence.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "trimElement"
- trimElement (required): (this.ElementClass) the element to be trimmed
## Return Value
undefined
