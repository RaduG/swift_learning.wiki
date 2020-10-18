## Create array with default values
```swift
var arr = Array(repeating: 0, count: 3) // arr == [0, 0, 0]
```

## Array length
```swift
let len = arr.count
```

## Array append
Of a single element:
```swift
arr.append(1)
```

Of another array:
```swift
arr += [10, 20]
```

## Changing array values

Of a single element:
```swift
arr[1] = 100
```

Of a slice:
```swift
arr[1...3] = [1, 2, 3]
```

If the right hand side argument has a different length:
```swift
// will remove element at index 3
arr[1...3] = [1, 2]
// will add a new element at position 4 
arr[1...3] = [1, 2, 3, 4] 
```

## Inserting an element
```swift
arr.insert(100, at: 3)
```
