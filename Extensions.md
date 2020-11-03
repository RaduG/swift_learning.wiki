## Overview
Extensions in Swift can:
* Add computed instance properties and computed type properties
* Define instance methods and type methods
* Provide new initializers
* Define subscripts
* Define and use new nested types
* Make an existing type conform to a protocol

Syntax:
```swift
extension SomeType {
  // extends functionality of SomeType
}

extension SomeType: Protocol1, Protocol2 {
  // extends SomeType with protocol conformance
}
```