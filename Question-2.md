# Playground

https://leetcode.com/playground/62WznQfG

# Description

Write a function that accepts any function as input and return a memoized version of that function.

A memoized function is a function that will not be recomputed if the same inputs were passed in previously. It will instead return a cached value.

Note that the function could accept any number of inputs. And those inputs could be anything. To determine if a passed value is equal to a previous value, you should use `===` equality check.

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
It may look like it the callCount should equal 1. 
However, since the second arrays do not === the first arrays passed in, it results in a cache miss.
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
The sum of nothing is zero. There was one cache hit so the callCount was 1.
The sum of 1 + 2 + 3 = 6, but since the inputs were re-ordered, there were no cache hits and the callCount was 3
*/
```

# Solution
```js
class LookupTree {
  private map = new Map<any, any>();

  private hasValue = false;

  private value: any = null;

  private getValueHelper(path: any, i: number): { value: any; success: boolean } {
    const key = path[i];
    if (Number.isNaN(key)) {
      return { value: undefined, success: false };
    }
    if (i >= path.length) {
      if (this.hasValue) {
        return { value: this.value, success: true };
      } else {
        return { value: undefined, success: false };
      }
    } else {
      if (this.map.has(key)) {
        return this.map.get(key).getValueHelper(path, i + 1);
      } else {
        return { value: undefined, success: false };
      }
    }
  }

  public getValue(path: any[]) {
    return this.getValueHelper(path, 0);
  }

  public setValueHelper(path: any[], i: number, value: any) {
    const key = path[i];
    if (i >= path.length) {
      this.value = value;
      this.hasValue = true;
    } else {
      if (!this.map.has(key)) {
        this.map.set(key, new LookupTree());
      }
      return this.map.get(key).setValueHelper(path, i + 1, value);
    }
  }

  public setValue(path: any[], value: any) {
    return this.setValueHelper(path, 0, value);
  }
}

function memoize<F extends (...params: any[]) => any>(func: F): F {
  const tree = new LookupTree();
  const newFunction = (...params: any[]) => {
    const cache = tree.getValue(params);
    if (cache.success) {
      return cache.value;
    }
    const result = func(...params);
    tree.setValue(params, result);
    return result;
  };
  return newFunction as F;
}
```

# Why A Good Question

- Memoization is an extremely relevant topic in JS development. It's something all JS developers should understand well.
- It tests the applicant's understanding of reference equality. For example, they might be tempted to JSON.stringify() the inputs.
- It tests the applicant's understanding of typescript. They will need some knowledge of generics to fully solve it.
- It requires some understanding of higher order functions, something that is very common in JS.
- It tests the applicant's algorithmic skill (without being a typical LeetCode style question). They can implement naively with a list of lists. Or they can implement it more optimally with a tree structure.
- The question can be simplified or extended. For example, you can assume only one input for a simpler version of the question. It can be made more complex by imposing a limit on the cache size (for example LRU Cache).
- Leads to followup questions on memory management. And can lead to an advanced discussion on the role WeakMaps could play in the implementation. And an opportunity to nerd out about how NaN !== NaN.
- Could be solved by a qualified applicant in a reasonable amount of time.

# Tests

All tests are included in the [playground](https://leetcode.com/playground/62WznQfG).
