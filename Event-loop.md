[SOURCES]
- https://medium.com/front-end-hacking/javascript-event-loop-explained-4cd26af121d4

### “How is JavaScript asynchronous and single-threaded ?”

The short answer is that JavaScript language is single-threaded and the asynchronous behaviour is not part of the JavaScript language itself, rather they are built on top of the core JavaScript language in the browser (or the programming environment) and accessed through the browser APIs.

***Heap*** - Objects are allocated in a heap which is just a name to denote a large mostly unstructured region of memory _(inner structure of JS)_

**Stack** - This represents the single thread provided for JavaScript code execution. Function calls form a stack of frames _(inner structure of JS)_

**Browser or Web APIs** - are built into your web browser, and are able to expose data from the browser and surrounding computer environment and do useful complex things with it. They are not part of the JavaScript language itself, rather they are built on top of the core JavaScript language, providing you with extra superpowers to use in your JavaScript code. For example, the Geolocation API provides some simple JavaScript constructs for retrieving location data so you can say, plot your location on a Google Map. In the background, the browser is actually using some complex lower-level code (e.g. C++) to communicate with the device’s GPS hardware (or whatever is available to determine position data), retrieve position data, and return it to the browser environment to use in your code. But again, this complexity is abstracted away from you by the API
_(***not*** a structure of JS)_

### Execution order

- when methods are called they are pushed to a `stack` as a `frames`
- since JS is single-threaded, methods are delayed using some external (to language) APIs
- ex. `setTimeout` - its execution is handed to the browser
- browser can push anything to call stack ***only** when it is empty (that is why execution of all frames need to finish before `setTimeout` callback is pushed to it and can execute)

```javascript
function main(){
  console.log('A');
  setTimeout(function display(){
    console.log('B');
  }, 0);
  console.log('C');
}
main();
//	Output
//	A
//	C
//      B
```

### Important pieces also called "Dictionary"

***blocking statement*** - piece of code (statement) that executes on call stack (and hence, blocks it), preventing any other code from executing (instead of ex. being handed to browser, to execute in it, allowing other code to run)

***tick*** - on run of event loop (one pool to call stack)

***web workers*** - they enable you to offload an expensive operation to a separate thread of execution, freeing up the main thread to do other things. Worker includes a separate message queue, event loop, and memory space independent from the original thread that instantiated it. Communication between the worker and the main thread is done via message passing, which looks very much like the traditional, evented code-examples we’ve already seen.

