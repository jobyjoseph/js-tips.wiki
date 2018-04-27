Variables declared using `let` are not hoisted.

```javascript
console.log(a);
let a;
```
Above code throws `ReferenceError: a is not defined`. It could have been `undefined` if it was `var` instead of `let`.
