## General rules
* Initialisers can overload on types, argument labels etc.
* Any `class` or `struct` that has default values for all its properties automatically gets an initialiser with no arguments.
* Any `struct` that does not explicitly implement any initialisers automatically gets a member-wise initialiser. If only some of the properties have default values, only those without may be passed to this constructor if the default values are fine for the others.

## Designated initialisers
Designated initialisers are initialisers that must not leave any properties unset. They must call one of their immediate superclass's initialisers **after** setting all properties they themselves declare/override are set.

```
class AutomaticCar: Car {
  let n_gears: Int
  override var currentSpeed: Double {
    didSet {
      if Int(currentSpeed) == 0 {
        self.gear = 0
      } else {
        self.gear = min(Int(currentSpeed / 10) + 1, n_gears)
      }
    }
  }

  init(topSpeed: Double, gears: Int) {
    self.n_gears = gears
    super.init(topSpeed: topSpeed)
  }
}
```

## Convenience initialisers
Convenience initialisers must call another initialiser in the same class and must ultimately call a designated initialiser. They are marked by the `convenience` keyword.

```swift
class AutomaticCar: Car {
  let n_gears: Int
  override var currentSpeed: Double {
    didSet {
      if Int(currentSpeed) == 0 {
        self.gear = 0
      } else {
        self.gear = min(Int(currentSpeed / 10) + 1, n_gears)
      }
    }
  }

  init(topSpeed: Double, gears: Int) {
    self.n_gears = gears
    super.init(topSpeed: topSpeed)
  }

  convenience init(nationalSpeedLimit: Double, gears: Int) {
    self.init(topSpeed: nationalSpeedLimit + 10.0, gears: gears)
  }
}
```

