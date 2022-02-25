**Call Stack**

The call stack is used by Javascript to keep track of multiple function calls. It is like a real stack in data structures where data can be pushed and popped and follows the Last In First Out (LIFO) principle. We use call stack for memorizing which function is running  right now.

[Example](https://github.com/YonatanQuintero/JS-Advanced-Concepts/blob/master/Callstack.js)

**Memory heap**

The heap is a different space for storing data where Javascript stores objects and functions. Unlike the stack, the engine doesn't allocate a fixed amount of memory for these objects. Instead, more space will be allocated as needed. Allocating memory this way is also called dynamic memory allocation.

**Web API**

Web API's run outside od the javascript runtime. Those Web API's are executed within the browser's Web API execution space.
`setTimeout()` for example, is a method of the `window` object (it can also invoked as `window.setTimeout()`. `window` is not all part of javascript (it's a browser object) and anything you ask the `window` to do for you is handled outside of the javscript runtime and by the browser's other capabilities. **The request for the Web API call originates from within the Javascript enviroment, but the execution of the API call actually runs outside of it**

This is the very reason that we can have asynchronous behavior in web applications. While the Javascript runtime (which is a synchronous enviroment that can only don one thing at a time) is doing its one thing, the browser can be doing something else.
`setTimeout()`, `alert()`, `navigator.geolocation`, `XMLHttpRequest` are all examples of Web APIs that run outside the JS engine.

