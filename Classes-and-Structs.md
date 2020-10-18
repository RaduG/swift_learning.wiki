## Overview
Structs and Classes are similar but have different purposes. Both can:
- hold data and functionality (properties, methods, initialisers)
- be extended (note to self: do not confuse with inheritance)
- conform to protocols
- implement subscript functionality

However:
- Structs are always passed by value (single reference), whereas Classes are passed by reference (multiple variables can point to the same instance)
- Classes provide inheritance
- Classes can be type casted
- Classes can have deinitialisers

Syntax:

```swift
class SomeClass {
  // body
}

struct SomeStruct {
  // body
}
```

## Initialisers
All attributes must have a value by the end of the initialisation process.

Example:


### Structs
Structs get by default 