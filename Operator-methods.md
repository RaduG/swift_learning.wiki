## Overview
Operators can be implemented on custom structs / classes. There are three types of operators:
* infix (binary)
* prefix
* postfix

## Binary operators
```swift
struct Vector2D {
  let x: Double
  let y: Double
}

extension Vector2D {
  static func + (left: Vector2D, right: Vector2D) -> Vector2D {
    return Vector2D(x: left.x + right.x, y: left.y + right.y)
  }
}

let vector1 = Vector2D(x: 5, y: 7)
let vector2 = Vector2D(x: 1, y: 10)
print(vector1 + vector2)
```

# Prefix operator
```swift
extension Vector2D {
  static prefix func -(vector: Vector2D) -> Vector2D {
    return Vector2D(x: -vector.x, y: -vector.y)
  }
}

let vector1 = Vector2D(x: 5, y: 7)
print(-vector1)
```

# Postfix operator
```swift
extension Vector2D {
  static postfix func ++(vector: Vector2D) -> Vector2D {
    return Vector2D(x: vector.x + 1, y: vector.y + 1)
  }
}

let vector1 = Vector2D(x: 5, y: 7)
print(vector1++)
```

