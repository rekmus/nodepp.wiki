### 1. Install C/C++ compiler

```source.sh
sudo yum install gcc-c++
```

### 2. Clone or unpack Node++

```source.sh
git clone https://github.com/rekmus/nodepp
```

### 3. Set files' flags

**m** and **silgy** scripts must have executable flags:

```source.sh
cd <your-project-dir>/src
chmod u+x m
chmod u+x silgy
```

### 4. Compile

```source.sh
./m
```

### 5. Run in a developer mode

```source.sh
./silgy
```
That's it. Your app should now be online on the port 8080. To stop it, press Ctrl+C.

For a normal, 'no-hangup mode', there are scripts in [bin](https://github.com/rekmus/nodepp/tree/master/bin) directory: [silgystart](https://github.com/rekmus/nodepp/blob/master/bin/silgystart) and [silgystop](https://github.com/rekmus/nodepp/blob/master/bin/silgystop). Make sure you set $NPP_DIR in your environment or in those scripts, adding:

```source.sh
export NPP_DIR=<your-project-dir>
```

To access ports 80 and 443 you need to be root.

### For typical 'dev/live' setup, see [silgy.org README](https://github.com/rekmus/nodepp.org).

It contains 12 simple steps how to prepare fresh Linux instance to host a small-to-medium-sized web application with HTTPS, using [silgy.org](https://silgy.org) source as an example.

## Troubleshooting

### Closed ports

For your own good, some cloud vendors (AWS being one of them) create instances with a very restricted security policy with only SSH port (22) open. You may need to edit that policy and add HTTP port you want to use, before AWS lets your browser in.

### Missing zlib

On some systems you may need to install zlib developer pack:

```source.sh
sudo yum install zlib-devel
```
