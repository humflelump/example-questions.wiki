# Code Playground

https://leetcode.com/playground/PeDfC2nM

# Description
You have written server code which gets key-value pairs out of a relational database. As your app scales, you notice that database is getting slowed down by the throughput of requests. You also notice that the load on the database stays relatively constant per query, even if you ask for multiple keys at the same.

Write a generic JS/TS class that handles batching of requests. The batching algorithm should work by waiting X milliseconds after the first request was made, then fire off a single request containing all the keys that were requested since then.

For example, if X=50ms and a request was made at t=10ms, t=20ms, and t=65ms, one query containing two keys should be made t=60ms, and a second query containing a single key should be made at t=115ms. If X=100ms, a single query containing 3 keys should be made at t=110ms.

The constructor of this class should take two inputs:
- an async function that accepts an array of keys (strings) and returns an array of values (should always be the same type)
- a positive integer X, representing how many milliseconds to wait after the first request before sending a batched request.

the class should have this interface:
```js
class QueryBatcher {
    constructor(getValues, millisecondsTimeout)
    public async getValue(key)
}
```
Notice that for ease of use, this batching process is left as an implementation detail. The method getValue accepts a single key and returns a single value. That way you don't have to make any major changes to the existing code.

### Example 1
```js
let startTime = Date.now();
function elapsedTime() {
  return Date.now() - startTime;
}

async function getValues(keys) {
  console.log(`queried ${keys} at ${elapsedTime()}`);
  await new Promise(res => setTimeout(res, 100));
  return keys.map(key => `${key}!`);
}

const queryBatcher = new QueryBatcher(getValues, 50);

queryBatcher.getValue('a').then(result => console.log(`'a' -> '${result}' at ${elapsedTime()}`));
queryBatcher.getValue('a').then(result => console.log(`'a' -> '${result}' at ${elapsedTime()}`));
setTimeout(() => {
  queryBatcher.getValue('b').then(result => console.log(`'b' -> '${result}' at ${elapsedTime()}`));
}, 25)
setTimeout(() => {
  queryBatcher.getValue('c').then(result => console.log(`'c' -> '${result}' at ${elapsedTime()}`));
}, 200)

/** Output (note that real times may be off by a few ms)
queried a,b at 50
'a' -> 'a!' at 150
'a' -> 'a!' at 150
'b' -> 'b!' at 150
queried c at 250
'c' -> 'c!' at 350
Explanation
The first 3 queries are batched and sent off at t=50ms. The results come back at t=150ms. 
The final query is sent at t=250ms. The result came back at t=250ms.
*/
```

### Example 2

```js
async function getValues(keys) {
  throw Error('Simulated DB Error')
  return keys.map(key => `${key}!`);
}

const queryBatcher = new QueryBatcher(getValues, 50);

queryBatcher.getValue('a').catch(err => console.log(err.message));
queryBatcher.getValue('b').catch(err => console.log(err.message));

/** Output
Simulated DB Error
Simulated DB Error
Explanation
Both getValue calls return a reference to the same error object.
*/
```

# Solution

```js
class QueryBatcher<ReturnType> {
  private getValues: (keys: string[]) => Promise<ReturnType[]>;

  private millisecondsTimeout: number;

  private requestedKeys = new Set<string>();

  private promiseMap: Record<
    string,
    { resolve: (val: ReturnType) => void; reject: (err: Error) => void }[]
  > = {};

  constructor(getValues: (keys: string[]) => Promise<ReturnType[]>, millisecondsTimeout: number) {
    this.getValues = getValues;
    this.millisecondsTimeout = millisecondsTimeout;
  }

  private getPromises(key: string) {
    return this.promiseMap[key] || [];
  }

  public async getValue(key: string): Promise<ReturnType> {
    if (this.requestedKeys.size === 0) {
      setTimeout(async () => {
        const keysClone = [...this.requestedKeys];
        this.requestedKeys.clear();
        try {
          const values = await this.getValues(keysClone);
          for (let i = 0; i < keysClone.length; i += 1) {
            const promiseObjects = this.getPromises(keysClone[i]);
            for (const promiseObj of promiseObjects) {
              promiseObj.resolve(values[i]);
            }
          }
        } catch (e) {
          for (const key of keysClone) {
            for (const promiseObj of this.getPromises(key)) {
              promiseObj.reject(e);
            }
          }
        }
        for (const key of keysClone) {
          delete this.promiseMap[key];
          this.requestedKeys.delete(key);
        }
      }, this.millisecondsTimeout);
    }
    return new Promise((resolve, reject) => {
      this.requestedKeys.add(key);
      this.promiseMap[key] ||= [];
      this.promiseMap[key].push({ resolve, reject });
    });
  }
}
```

# Why A Good Question?

- I think it is fairly applicable to the type of work devs frequently do. A common task I do is some sort of manipulation of async functions. For example batching requests, queuing requests, memoizing requests, etc. It is usually some of the more challenging code I have to write for day-to-day work.
- It can be framed as an open-ended question: "Given that you have many requests slowing the DB, what can you do about it". The applicant could give answers like batch the requests, throttle/queue the requests, or use a different DB solution.
- It requires a solid grasp of asynchronous code and promises. This is crucial to be a JS developer.
- It's easy to make subtle errors in the code, so you will likely see how the applicant responds to debugging.
- It's a good test of typescript since it requires some understanding of generic types.
- A good applicant should be able to complete the task in a reasonable amount of time. 

# Tests

All tests are included in the [playground](https://leetcode.com/playground/PeDfC2nM).
