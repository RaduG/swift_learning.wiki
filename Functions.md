## Basics

```swift
func hello(who: String) -> String {
    return "Hello, \(who)"
}
```

Is invoked as:

```swift
let greeting = hello(who: "Radu")
```

By default the argument labels are mandatory. The labels can be different to the actual variable name:

```swift
func hello(who name: String) -> String {
    return "Hello, \(name)"
}

let greeting = hello(who: "Radu")
```

Or can be removed altogether:

```swift
func hello(_ name: String) -> String {
    return "Hello, \(name)"
}

let greeting = hello("Radu")
```

Functions are referred to by their labels:
```swift
// someFunc(_:_:_:)
func someFunc(_ a: Int, _ b: Int, _ c: String) {}

// someOtherFunc(a:b:c:)
func someOtherFunc(a: Int, b: Int, c: String) {}

// lastFunc(aa:bb:cc:)
func lastFunc(aa a: Int, bb b: Int, cc c: String) {}
```

Functions without return statements still return `Void`.
```swift
func someFunc() {
    print("abc")
}

let a = someFunc()
a == Void() // true
```

## Tuples as return values
```swift
func minMax(_ arr: [Int]) -> (min: Int, max: Int) {
    let min = arr.min()! // .min returns Int?
    let max = arr.max()! // .max returns Int?
    
    return (min, max)
}

let ret = minMax([10, 20, 30, 1, 2, 3])

// Can access items using indices
print("Min: \(ret.0), Max: \(ret.1)") // Min: 1, Max: 30
// Or labels
print("Min: \(ret.min), Max: \(ret.max)") // Min: 1, Max: 30
```

## Implicit return
If the body of a function is a single expression, its value is implicitly returned.

```swift
func sayHello(to name: String) -> String {
    "Hello, \(name)"
}

print(sayHello(to: "Radu"))
```