When using React Native, you're going to be running your JavaScript code in two environments:

- In most cases, React Native will use **JavaScriptCore**, the JavaScript engine that powers Safari. Note that on iOS, JavaScriptCore does not use JIT due to the absence of writable executable memory in iOS apps.
- When using Chrome debugging, all JavaScript code runs within Chrome itself, communicating with native code via WebSockets. Chrome uses **V8** as its JavaScript engine.