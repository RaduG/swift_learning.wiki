## Basic syntax
```swift
enum SomeEnum {
  // enum code
}
```

Enumeration items are defined using `case`.

```swift
enum CompassPoint {
  case north
  case east
  case south
  case west
}

// or

enum CompassPoint {
  case north, east, south, west
}
```

## Case values
The cases don't need to hold explicit values, as each case is a standalone type.

```swift
let direction = CompassPoint.east

// or, if the type can be inferred, the enum name can be dropped

let otherDirection: CompassPoint = .north
```

## Matching cases
Use switch:
```swift
func whereAmIGoing(_ to: CompassPoint) {
  switch to {
  case .north:
    print("You are going north")
  case .east:
    print("You are going east")
  case .south:
    print("You are going south")
  case .west:
    print("You are going west")
  }
}

whereAmIGoing(.east) // or whereAmIGoing(CompassPoint.east)
```

## Iterable enums
To make an Enum iterable, have the type implement the `CaseIterable` protocol. The compiler automatically adds an implementation. The result is having the `allCases` attribute, which can be iterated over:

```swift
enum CompassPoint: CaseIterable {
  case north, east, south, west
}

for c in CompassPoint.allCases {
  whereAmIGoing(c)
}
```