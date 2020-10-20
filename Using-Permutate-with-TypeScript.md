# Using Permutate with TypeScript

## Initializing

Permutate is a class that expects an array of numbers when initialized. 

```ts
import Permutate from "permutate";

const permutate = new Permutate([1, 2, 3])
```

## Finding Permutations

Permutate makes it easy to find permutations. Just use the `getPermutations()` method.

```ts
import Permutate from "permutate";

const permutate = new Permutate([1, 2]);

permutate.getPermutations();
```

This will return an array of arrays of numbers of all of the possible permutations. For example, this is what it would return if the array is `[1, 2]`

```
[[1, 2],[2, 1]]
```