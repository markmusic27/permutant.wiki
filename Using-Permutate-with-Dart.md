# Using Permutate with Dart

## Initializing

Permutate is a class that has a property of `arr` which is just the list of numbers expected when initialized

```dart
import 'package:permutate/dart/permutate.dart';

var permutate = Permutate(arr: [1, 2, 3])
```

## Finding Permutations

Permutate makes it easy to find permutations. Just use the `getPermutations()` method.

```dart
import 'package:permutate/dart/permutate.dart';

var permutate = Permutate([1, 2]);

permutate.getPermutations();
```

This will return an array of arrays of numbers of all of the possible permutations. For example, this is what it would return if the list is `[1, 2]`

```
[[1, 2],[2, 1]]
```