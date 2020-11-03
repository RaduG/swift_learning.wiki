## Basic example

```swift
struct Queue<T> {
  var items = [T]()

  mutating func push(_ element: T) {
    items.append(element)
  }

  mutating func pop() -> T {
    return items.removeFirst()
  }
}

var q = Queue<String>()
q.push("abc")
q.push("def")
print(q.pop())
print(q.pop())
```

## Extending a generic
Instead of declaring the extension as having a generic type, the generic type in the original class's declaration is available in the extension automatically.

```swift
extension Queue {
  func toList() -> [T] {
    return items
  }
}

var q = Queue<String>()
q.push("abc")
q.push("def")
print(q.toList())
```

## Generic type constraints
```swift
func someFunc<T: SoneType, U: SomeProtocol & SomeOtherProtocol>(_ x: T, _ y: U) {}
```

## Associated types
```swift
protocol Container {
  associatedtype Item

  var size: Int { get }
  mutating func push(_ item: Item)
  mutating func pop() -> Item
}


struct IntQueue: Container {
  typealias Item = Int

  var items = [Int]()
  var size: Int {
    items.count
  }

  mutating func push(_ item: Int) {
    items.append(item)
  }

  mutating func pop() -> Int {
    return items.removeFirst()
  }
}


struct Queue<Item> {
  var items = [Item]()
  var size: Int {
    items.count
  }

  mutating func push(_ element: Item) {
    items.append(element)
  }

  mutating func pop() -> Item {
    return items.removeFirst()
  }
}
```


