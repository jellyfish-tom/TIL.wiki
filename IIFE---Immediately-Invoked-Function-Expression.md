[SOURCES]
- https://wesbos.com/es6-block-scope-iife/

Immediately Invoked Function Expression

```javascript
(function() {
    var name = 'wes';
})();
```

An IIFE function runs itself immediately, and it creates a scope where nothing is going to leak into the parent scope. In our case, nothing is going to leak into the global scope of the window.

If I needed to access our function’s name, obviously, I’d have to do a console.log inside of the IIFE function, but the important thing is that it’s no longer leaking into the global scope.

With let and const variables, we don’t need a function for our variables to be scoped to that.

Why? Because let and const use block scope.