## Overview
As Swift uses ARC to clear unreachable objects, reference cycles are problematic. To solve this, it is possible to declare weak references. A weak reference must always be of an optional type as ARC will set it to nil on cleanup.

In this example, nothing gets printed, as person1 has a strong reference of school1 and vice-versa:
```swift
class Person {
  let name: String
  var school: School?

  init(_ name: String) {
    self.name = name
  }

  deinit {
    print("Cleaning Person \(name)")
  }
}

class School {
  let name: String
  var pupils = [Person?]()

  init(_ name: String) {
    self.name = name
  }

  func addPupil(_ pupil: Person?) {
    pupils.append(pupil)
  }

  deinit {
    print("Cleaning School \(name)")
  }
}

var person1: Person? = Person("Radu")
var school1: School? = School("Some School")
person1!.school = school1!
school1!.addPupil(person1!)
person1 = nil
school1 = nil
```

However, if `Person`'s reference to a school is weak, then the memory can be cleaned:

```swift
class Person {
  let name: String
  weak var school: School?

  init(_ name: String) {
    self.name = name
  }

  deinit {
    print("Cleaning Person \(name)")
  }
}

class School {
  let name: String
  var pupils = [Person?]()

  init(_ name: String) {
    self.name = name
  }

  func addPupil(_ pupil: Person?) {
    pupils.append(pupil)
  }

  deinit {
    print("Cleaning School \(name)_")
  }
}

var person1: Person? = Person("Radu")
var school1: School? = School("Some School")
person1!.school = school1!
school1!.addPupil(person1!)
person1 = nil
school1 = nil
```

Both deinitialisers are called.