[SOURCES]
- https://www.youtube.com/watch?v=MY0UBGX2FtA

### Function Statement
Just a definition
```javascript
function foo() {
}
```
## Function Expression
Any valid unit of code that resolves to a value.
So:
definition + assignment
```javascript
let foo = function() { //using anonymous function
}
// it can be named also
let foo = function bar() {
    console.log("am confused");
}
```
### IIFE (Immediately Invoked Function Expression)

Code that is defined and immediately runned in oneliner, without syntactic separation between definition and call.
```javascript
(function foo(){
   console.log("I got runned!"); 
})();
```
This on the other hand, will **not** work.
```javascript
function foo() {
    console.log("Not runned:(");
}();
```
cause this actually translates to:
```javascript
function foo() {
    console.log("Not runned:(");
}
();
```

It needs to be wrapped with parentheses. 
Everything wrapped with parentheses will be interpreted as an expression.

It can be used to narrow scope, often libraries use that to separate their code from the client (program that will use them) code.
Everything inside an expression (variable, function, whatever) will not be accessible outside of an expression.