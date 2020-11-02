## Overview
In Swift, objects that implement the `Error` can be **thrown**. Enums are particularly good for this.

```swift
enum ATMError: Error {
  case invalidPin
  case cardNotReadable
  case insufficientFunds(requestedAmount: Int, balance: Int)
}

throw ATMError.insufficientFunds(requestedAmount: 100, balance: 80)
```

However, compared to other languages, `throw` is closer to `return` in terms of performance as raising an error does not require the frame stack to be unwind.

## Functions that throw errors
Functions that throw errors must be declared as such by including the keyword `throws` before the return type declaration. 

```swift
func someFunc(a: Int, b: Double) throws -> String
```