## Declaration
```swift
var dict = [String: Int]() // String keys, Int values
```

## Setting elements
```swift
dict["key"] = value
```

## Removing elements
```swift
dict["key"] = nil
```

## Length
```swift
dict.count
```

## Iteration
Over k, v pairs:
```swift
for (key, value) in dict {
    //
}
```

Over keys:
```swift
for key in dict.keys {
    //
}
```

Over values:
```swift
for value in dict.values {
    //
}
```

