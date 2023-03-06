# Playground

https://leetcode.com/playground/62WznQfG

# Description

Write a function that accepts any function as input and return a memoized version of that function.

A memoized function is a function that will not be recomputed if the same inputs were passed in previously. It will instead return a cached value.

Note that the function could accept any number of inputs. And those inputs could be anything. To determine if passed value is equal to a previous value, you should use `===` equality check.

### Example 1

```js
let callCount = 0;
const add = memoize(function (a, b) {
  callCount += 1;
  return a + b;
});

console.log(add(2, 2));
console.log(add(2, 2));
console.log(callCount);
/** Output
4
4
1
Explanation
2 + 2 = 4, but the function was only evaluated once because the result of 2 + 2 was cached.
*/
```

# Example 2
```js
let callCount = 0;
const concat = memoize(function (arr1, arr2) {
  callCount += 1;
  return arr1.concat(arr2);
});

console.log(add([1,2], [3,4]));
console.log(add([1,2], [3,4]));
console.log(callCount);


/** Output
[ 1, 2, 3, 4 ]
[ 1, 2, 3, 4 ]
2
Explanation
It may look like it the callCount should equal 1. However, since the second arrays do not === the first arrays passed in, it results in a cache miss.
*/
```

# Example 3
```js
let callCount = 0;
const sum = memoize(function (...params) {
  callCount += 1;
  return params.reduce((a, b) => a + b, 0);
});

console.log(sum());
console.log(sum());
console.log(callCount);
console.log(sum(1, 2, 3));
console.log(sum(3, 2, 1));
console.log(callCount);


/** Output
0
0
1
6
6
3
Explanation
The sum of of no numbers is zero. There was one cache hit so the callCount was 1.
The sum of 1 + 2 + 3 = 6, but since the inputs were re-ordered, there were no cache hits and the callCount was 3
*/
```

