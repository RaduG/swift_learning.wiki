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

## Structs and Enums are value types
They are always passed by value. Example:

```swift
struct Time {
  var seconds: Int = 0

  mutating func tick() {
    self.seconds += 1
  }
}

var t1 = Time()
print("t1: \(t1.seconds)") // 0
t1.tick()
print("t1: \(t1.seconds)") // 1
var t2 = t1 // ~equivalent to t2 = Time(t1.seconds)
print("t2: \(t2.seconds)") // 1
t1.tick()
print("t1: \(t1.seconds)") // 2
print("t2: \(t2.seconds)") // 1
```

Note that the `mutating` keyword is used to mark that the method mutates the struct. With structs, to mutate the struct, the attribute being changed also has to be a `var`. If the struct is created as a constant (with `let`), all attributes are automatically constants. Example:

```swift
let t3 = Time()
t3.tick()
```
Will cause a compiler error:
```
structs_and_classes.swift:41:4: error: cannot use mutating member on immutable value: 't3' is a 'let' constant
t3.tick()
~~ ^
structs_and_classes.swift:40:1: note: change 'let' to 'var' to make it mutable
let t3 = Time()
^~~
var
```

## Identity operator
Use `===` and `!==`:

```swift
let person1 = Person(firstName: "John", lastName: "Doe")
let person2 = person1
let person3 = Person(firstName: "John", lastName: "Doe")

print(person1 === person2) // true
print(person1 === person3) // false
print(person1 !== person3) // true
```

## Lazy properties
Evaluation of properties can be deferred until they are needed. Example:

```swift
class SomeOtherClass {
  lazy var property: Void = print("Property was initialised")
  let someValue: Int

  init(someValue: Int) {
    self.someValue = someValue
  }
}

let inst = SomeOtherClass(someValue: 100)
print(inst.someValue)
print("Calling .property")
print(inst.property)
```

## Computed properties
Properties may have getter and setter functions.

```swift
