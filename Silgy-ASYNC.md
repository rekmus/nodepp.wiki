## Overview

Silgy is – like Node.js – an asynchronous, single threaded machine. This is the fastest web server design that exists today. For the simple application that doesn't use any external resources, it's perfectly fine. Each request should take no more than 10–100 µs. But when we wanted to call a remote service, like i.e. Facebook API, we should expect the call to take seconds rather than microseconds. And this would be far too long to block the main server thread, because each client would need to wait until the external call returns:

<div align="center"><img src="https://minishare.com/show?p=c4l7Duho&i=2" width=210></div>

To solve this, we need some kind of parallel processing. It can either be multithreading or multiprocessing. Silgy uses multiprocessing. Communication between processess is realized via standard POSIX message queues. Apart from convenient data exchange, message queues provide natural load balancing: the first svc process that is able to receive the message, atomically removes it from the queue.

`silgy_app` can then serve as a gateway or just handle those request that won't take too long. The exact treshold will depend on the required latency and the traffic, however we mostly look at the range of 1–10 ms.

`silgy_svc` process(es) will then handle those request that need longer processing:

<div align="center"><img src="https://minishare.com/show?p=c4l7Duho&i=3" width=400></div>

`silgy_app` process can continue serving incoming requests and with every loop will check the message queue whether `silgy_svc` call has returned. When it has, it will write the response back to the client.

## Setting up

Let's suppose we have a simple application that didn't use any external resources. The whole logic is in [silgy_app](https://github.com/silgy/silgy/blob/master/src/silgy_app.cpp). One day we decide to add "Login with Facebook" feature. We would then enable ASYNC and put CALL_REST logic in [silgy_svc](https://github.com/silgy/silgy/blob/master/src/silgy_svc.cpp). Then we would need to modify the start script ([silgystart](https://github.com/silgy/silgy/blob/master/bin/silgystart)) and set SILGY_SVC_PROCESSES to be more than 0. Our application will now consist of at least 2 processes: `silgy_app` (gateway and non-blocking logic) and `silgy_svc` (services that may block).

Because each `silgy_svc` process can potentially block, we may want to set SILGY_SVC_PROCESSES to some higher number, depending on the expected load. It can be roughly equal to average number of user sessions active at the same time.
