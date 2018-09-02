[SOURCES]

https://medium.freecodecamp.org/write-modern-asynchronous-javascript-using-promises-generators-and-coroutines-5fa9fe62cf74

- callback hell - lets just forget about that shameful time

CH was to be solved with Promises. 
Id haven't actually worked. 

- promise hell - not really working that much better than callbacks
- ES6/ES7 introduces async/await - that works. Asynchronous code looking and feeling like synchronous one. WIN.

and than come the:

### Generators

Generators are a great metaprogramming tool. They can be used for things like lazy evaluation, iterating over memory intensive data sets and on-demand data processing from multiple data sources using a library like RxJs.

However, we wouldn’t want to use generators alone in production code because they forces us to reason about a process over time. And each time we call next, we jump back to our generator like a GOTO statement.

Coroutines understand this and remedy this situation by wrapping a generator and abstracting away all of the complexity.

**Coroutines allow us to yield our asynchronous functions one line at a time, making our code look synchronous.**

Let’s establish some basic rules to using coroutines:

1. Any function to the right of a yield must return a Promise.
2. If you want to execute your code now, use co.
3. If you want to execute your code later, use co.wrap.
4. Make sure to chain a .catch at the end of your coroutine to handle errors. Otherwise, you should wrap your code in a try/catch block.
5. Bluebird’s Promise.coroutine is the equivalent to Co’s co.wrap and not the co function on it’s own.

Note that multiple processes can be run concurrently with single coroutine. Result of it just needs to be destructurized. 