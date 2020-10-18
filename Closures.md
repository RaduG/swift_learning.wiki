Syntax:
```swift
{ (params) -> returnType in
    statements
}
```

Example:
```swift
reduce(
  { (a: Int, b: Int) -> Int in
        a + b
}, vals: [10, 20, 30])
```

Types can also be inferred from context:
```swift
reduce({a, b in
        a + b
}, vals: [10, 20, 30])
```

An even shorter form is possible for closure expressions:
```swift
reduce({ $0 + $1 }, vals: [10, 20, 30])
```

Trailing closures help make the code look better by providing closures outside the argument list when calling a function. The closure must be the last argument.

```swift
func map<T, U>(vals: [T], f: (T) -> U) -> [U] {
    var result = [U]()
    if vals.count == 0 {
        return result
    }

    for v in vals {
        result.append(f(v))
    }

    return result
}

// Normal form
map(vals: ["abc", "defg", "hijlk"], f: { $0.count })

// Trailing closure
map(vals: ["abc", "defg", "hijlk"]) {
    $0.count
}
```

It's also possible to have multiple trailing closures, however all but the first one need to be called by label. This works in swift 5.3 and up only.

```swift
func httpGetRequest(to endpoint: String, onSuccess: (String, Int) -> Void, onError: (String, Int) -> Void) {
    if endpoint.count > 5 {
        onSuccess("great", 200)
    } else {
        onError("oops", 400)
    }
}

httpGetRequest(to: "/items") { response, statusCode in 
    print("Successful request! \(response) \(statusCode)")
} onError: { response, statusCode in 
    print("Failed request \(response) \(statusCode)")
}

httpGetRequest(to: "/its") { response, statusCode in 
    print("Successful request! \(response) \(statusCode)")
} onError: { response, statusCode in 
    print("Failed request \(response) \(statusCode)")
}
```

Closures can be bound to the enclosing scope:

```swift
func makeIncrementer(forIncrement amount: Int) -> () -> Int {
    var runningTotal = 0
    func incrementer() -> Int {
        
        runningTotal += amount
        return runningTotal
    }
    return incrementer
}
```
In this case
