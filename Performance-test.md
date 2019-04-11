## Purpose

Determine the better perfoming socket reading/writing methods: **read**/**write** or **recv**/**send**.

## Specs

Machine: AWS [EC2](https://aws.amazon.com/ec2/instance-types) t2.micro (1 vCPU ‒ Intel Xeon, 1 GB RAM), Amazon Linux AMI 2018.03

Silgy version: 4.0.1

There were two Silgy apps:

1. Server: Silgy Hello World as it was, and with tweaked engine version (with recv/send instead of read/write), running in user space (as `ec2-user`)
2. Client: [perf](https://github.com/silgy/perf) with 10 `silgy_svc` processes, started as `root`

There were 4 tests, every time with freshly started server:

1. read/write version queried by 10 simultaneous batches @ 100 requests each, 3 series

2. recv/send version queried by 10 simultaneous batches @ 100 requests each, 3 series

3. read/write version queried by 10 simultaneous batches @ 200 requests each, 3 series

4. recv/send version queried by 10 simultaneous batches @ 200 requests each, 3 series

## Results

The results, grouped by the methods sets:

* read/write

    ```
    --------------------------------------------------
    Memory: 4 880 kB (4.77 MB / 0.00 GB)
    --------------------------------------------------

                req: 3000
            average: 0.041 ms
    connections HWM: 10


    --------------------------------------------------
    Memory: 5 048 kB (4.93 MB / 0.00 GB)
    --------------------------------------------------

                req: 6000
            average: 0.037 ms
    connections HWM: 10
    ```

* recv/send

    ```
    --------------------------------------------------
    Memory: 4 788 kB (4.68 MB / 0.00 GB)
    --------------------------------------------------

                req: 3000
            average: 0.032 ms
    connections HWM: 10


    --------------------------------------------------
    Memory: 4 788 kB (4.68 MB / 0.00 GB)
    --------------------------------------------------

                req: 6000
            average: 0.039 ms
    connections HWM: 10
    ```

## Conclusion

Although there was no clear performance winner, with both versions hovering around 37 μs (actually combined averages are 39 and 35.5 μs), yet there is clear difference in memory usage in favour of recv/send. This set is also more portable, as for example we can't use read/write for sockets on Windows.
