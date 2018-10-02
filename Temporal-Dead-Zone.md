When a regular variable created using var is hoisted to the top of its scope, it’s initialized with the value undefined (as stated above), which is what allows us to be able to reference a normal variable before it has a value declared through assignment.
```javascript
console.log(x); // undefined
var x = 10;
```
because of hoisting it actully is like this:
```javascript
var x = undefined;
console.log(x); // undefined
x = 10;
```
Variables declared with let are hoisted, but crucially, they are not automatically initialised with the value undefined, which means that the following code produces an error:
```javascript
console.log(x); // Uncaught ReferenceError: x is not defined
let x = 10;
```
This error is caused by the **Temporal Dead Zone** (TDZ). The TDZ exists from the moment the scope is initialized to the moment the variable is declared. To fix the ReferenceError, we need to declare the variable before trying to access it:

To fix
```javascript
let x
console.log(x); // Uncaught ReferenceError: x is not defined
x = 10;
```

Another example: 

***IN ES6:***
// Before block-scoped identifier: typeof => ReferenceError
```javascript
console.log(typeof tdzVariable === 'undefined'); // ReferenceError
const tdzVariable = 'I am initialized.';
```
***IN ES5:***
```javascript
console.log(typeof undeclaredVariable === 'undefined'); // true
```