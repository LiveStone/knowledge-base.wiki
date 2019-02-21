<details>
  <summary><b>Ice Factory</b></summary>

**Pros:**
* No need for 'this' & 'new'
* Immutable result object (yet shallow)

**Cons:**
* A little bit complicated syntax.

```js
function makeSomething({ member }) {
  let secret = 'Clousure secret';
  const { other } = makeSomethingElse();
  
  function method () {
    // код, который использует "member" и "secret"
  }

  return Object.freeze({ 
    other,
    method
  });
}

//здесь свойство secret недоступно
const thing = makeSomething();
thing.secret; // undefined
```

</details>

<details>
  <summary><b>Call sequence for async jobs</b></summary>

```js
const waitFor = (ms) => new Promise(r => setTimeout(r, ms));

[1, 2, 3].map((num) => async () => {
    await waitFor(2000);
    console.log(num);
}).reduce((result, job) => result.then(() => job()), Promise.resolve());

console.log('Done');
```

</details>