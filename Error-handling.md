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

## Handling throwing code
To execute a function that can throw an error, `try` must always be used:

```swift
enum Errors: Error {
  case evenNumber
}

func functionThatThrows(_ n: Int) throws -> Int {
  if n % 2 == 0 {
    throw Errors.evenNumber
  }

  return n
}

let n = try functionThatThrows(100) // without try, a compiler error is triggered
```

It is possible to automatically convert the result of a try expression into an Optional  using `try?`:

```swift
let n = try? functionThatThrows(100)
if n == nil {
    print("Error thrown!")
}
```

It is also possible to disable error propagation by using `try!`, which will in turn cause a runtime error if an error is actually thrown by that expression.

```swift
let n = try! functionThatThrows(101) // we know that this will not raise an error
```

## Do-catch
Errors can be caught by using the `do-catch` statement together with `try` expressions. The catch clauses don't have to be exhaustive (unlike case statements).

```swift
do {
  try expression1
  // other statements
  try expression2
} catch ErrorType1, ErrorType2 {
  //
} catch ErrorType1 where ... {
  //
} catch {
  // catch all / fallback
}
```