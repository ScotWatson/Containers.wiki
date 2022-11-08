# Introduction

Welcome to the Containers wiki! This API provides several containers, some of which are intended to replace built-ins, while others are intended to extend the repertoire of containers available.

# Sequence
This is intended to replace the Javascript built-in Array and form a basis for a replacement of the Javascript built-in String. It also provides class DataSequence, which provides the same functionality as class Sequence and behaves similarly to std::vector in C++.

## Advantages over Javascript Built-ins
* This API provides the class Sequence, which includes methods found in both Array and String.
* Array allows "sparse arrays", which reduces code performance. class Sequence does not support this.
* class Sequence requires the specification of the class of the elements. This provides guarantees about what members will be available.

# Queue


# Map

# Set

