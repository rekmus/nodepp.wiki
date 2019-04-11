Purpose: determine the better perfoming socket reading/writing methods: **read**/**write** or **recv**/send**.

Silgy version: 4.0.1

Machine: AWS EC2 t2.micro

There were two Silgy apps:

1. Hello World as it is
2. [perf](https://github.com/silgy/perf) with 10 silgy_svc processes

There were 4 tests:

1. Engine with read/write queried by 10 simultaneous batches @ 100 requests each

2. Engine with recv/send queried by 10 simultaneous batches @ 100 requests each

3. Engine with read/write queried by 10 simultaneous batches @ 200 requests each

4. Engine with recv/send queried by 10 simultaneous batches @ 200 requests each
