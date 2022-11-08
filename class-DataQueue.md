# Introduction

# constructor
## Arguments
* Does not support empty argument list
* Does not support single argument list
* byteCapacity: (Integer) the capacity of the queue

# reserve
## Arguments
* byteLength: 
## Return Value
(MemoryView) the view of the memory that is reserved for dequeue

# enqueue
## Arguments
* byteLength: 
## Return Value
(MemoryView) the view of the memory that is reserved for enqueue

# dequeue
## Arguments
* byteLength (required): (MemoryView)
## Return Value
undefined

# isEmpty
## Arguments
* Supports empty argument list
## Return Value
(Boolean) true if the queue is empty, false otherwise

# remainingSpaces
## Arguments
* Supports empty argument list
## Return Value
(Integer) number of remaining spaces in the queue

# get buffer
(ArrayBuffer) the underlying buffer
