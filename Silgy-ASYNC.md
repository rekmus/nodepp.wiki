## Overview

Silgy is – like Node.js – an asynchronous, single threaded machine. This is the fastest web server design that exists today. For the simple application that doesn't use any external resources, it's perfectly fine. Each request should take no more than 10–100 µs. But when we wanted to call a remote service, like i.e. Facebook API, we should expect the call to take seconds rather than microseconds. And this would be far too long to block the main server thread, because each client would need to wait until the external call returns. To solve this, we need some kind of parallel processing. It can either be multithreading or multiprocessing. Silgy uses multiprocessing.

## Example

Let's suppose we have a simple application that didn't use any external resources. The whole logic is in [silgy_app](https://github.com/silgy/silgy/blob/master/src/silgy_app.cpp). One day we decide to add "Login with Facebook" feature. We would then enable ASYNC and put CALL_REST logic in [silgy_svc](https://github.com/silgy/silgy/blob/master/src/silgy_svc.cpp). Then we would need to modify the start script ([silgystart](https://github.com/silgy/silgy/blob/master/bin/silgystart)) and set SILGY_SVC_PROCESSES to be more than 0. Our application will now consist of at least 2 processes: `silgy_app` (gateway and non-blocking logic) and `silgy_svc` (services that may block).

Because each `silgy_svc` process can potentially block, we may want to set SILGY_SVC_PROCESSES to some higher number, depending on the expected load. It can be roughly equal to average number of user sessions active at the same time.
