<details>
  <summary><b>Ice Factory</b></summary>
  <p>

Pros:
* No need for 'this' & 'new'
* Immutable result object (yet shallow)

Cons:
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
</p>
</details>