**Call Stack**

The call stack is used by Javascript to keep track of multiple function calls. It is like a real stack in data structures where data can be pushed and popped and follows the Last In First Out (LIFO) principle. We use call stack for memorizing which function is running  right now. [Example](https://github.com/YonatanQuintero/JS-Advanced-Concepts/blob/master/Callstack.js)

Javascript is a single threaded programming language. This means that only one piece of code can run at a time, on a **single main thread**, and everything else is **blocked** until an operation completes.

But we don't **wait** or **get blocked** for a certain asyncrhonous task to complete! 

Luckily, Javascript is a **non-blocking** language

**Memory heap**

The heap is a different space for storing data where Javascript stores objects and functions. Unlike the stack, the engine doesn't allocate a fixed amount of memory for these objects. Instead, more space will be allocated as needed. Allocating memory this way is also called dynamic memory allocation.

**Web API**

Web API's run outside of the javascript runtime. Those Web API's are executed within the browser's Web API execution space.
`setTimeout()` for example, is a method of the `window` object (it can also invoked as `window.setTimeout()`. `window` is not all part of javascript (it's a browser object) and anything you ask the `window` to do for you is handled outside of the javscript runtime and by the browser's other capabilities. **The request for the Web API call originates from within the Javascript enviroment, but the execution of the API call actually runs outside of it**

This is the very reason that we can have asynchronous behavior in web applications. While the Javascript runtime (which is a synchronous enviroment that can only don one thing at a time) is doing its one thing, the browser can be doing something else.
`setTimeout()`, `alert()`, `navigator.geolocation`, `XMLHttpRequest` are all examples of Web APIs that run outside the JS engine.

**Callback Queue - Task Queue**

To perform asynchronous  tasks, Javascripts utilises **WebAPIs**.

WebAPIs are part of the browser and not Javascript runtime. So Javascript runtime interfaces with WebAPIs and enables us to perform asynchronous tasks while not blocking the main thread at the same time!

In most of the cases, when we initiate an async task, we provide a callback function, which executes when the time taking async task completes. This callback function needs to get back to the Call Stack for getting executed. Now the question arises when do we exactly push this callback function to the Callstack?

Basically, 

_Whenever a async task completes, the callback function associated with the async task gets pushed to the Task Queue_ [Example](https://github.com/YonatanQuintero/JS-Advanced-Concepts/blob/master/Callback-Queue.js)

**Job Queue**

ES6 introduced the concept fo the Job Queue, **which is used by Promises** (also introduced in ES6). It's a way to execute the result of an async function as soon as posible, rather than being put at the end of the call stack.

_So whenever we use Promise for an async task, after the promise is resolved, the callback associated with the promise is pushed to the Job Queue._ [Job Queue](https://github.com/YonatanQuintero/JS-Advanced-Concepts/blob/master/Job-Queue.js)

**Event Loop**

The event loop monitors the Callback Queue and Job Queue and decides what needs to be pushed to the Call Stack.

Basically following are few simple rules, which decides what needs to be pushed to the Call Stack and in what order,

1. When the Javascript file first loads in the browser, **global context gets pushed to the Call Stack**, i.e., the main function of Javascript gets executed.

2. In order, syncrhonous code gets executed and **any synchronous function is pushed to the Call stack, in order it is found**

3. Whenever an async task is perfomed using WebAPIs, a callback associated with that task gets pushed to the Task Queue **when the async task gets completed**

4. Whenever an async task is performed using  Promise, the callback associated with Promise is pushed to the Job Queue **when Promise gets resolved**

5. If we have a current execution context present in Call Stack and no more sync code is ledt to be executed, **the next function is taken from Job Queue, if Job Queue is not empty**

6. If we have a current execution context present in Call Stack and no more sync code is left to be executed, **the next function is taken from Task Queue, if Job Queue is empty**

![Javascript runtime](https://raw.githubusercontent.com/YonatanQuintero/JS-Advanced-Concepts/master/images/js-runtime.png)



