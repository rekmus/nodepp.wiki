The steps below are simplified. If you prefer full step-by-step tutorial, it's available here:

[Putting your web application online](https://nodepp.org/docs/tutorials)

### 1. Install C/C++ compiler

```source.sh
sudo yum install gcc-c++          # RH
sudo apt install g++              # Ubuntu
```

For other distributions see [Cheat Sheets](https://nodepp.org/docs/cheat_sheets).

### 2. Get Node++

```source.sh
wget https://nodepp.org/nodepp_3.2.0.tar.gz
```

### 3. Unpack

```source.sh
mkdir npp_hello
tar xpzf nodepp_3.2.0.tar.gz -C npp_hello
```

### 4. Compile

```source.sh
cd npp_hello/src
./m
```

### 5. Run in a developer mode (in foreground)

```source.sh
./t
```

### 6. Open the browser and navigate to `localhost:8080`

You should see something like this:

<div align="center">
<img src="https://nodepp.org/screenshots/npp_hello_localhost.png" width=600>
</div>

To stop, press `Ctrl`+`C`.

For a normal, 'no-hangup mode', there are scripts in [bin](https://github.com/rekmus/nodepp/tree/master/bin) directory: [nppstart](https://github.com/rekmus/nodepp/blob/master/bin/nppstart) and [nppstop](https://github.com/rekmus/nodepp/blob/master/bin/nppstop). Make sure you set $NPP_DIR in your environment, adding to your `~/.bashrc` or `~/.bash_profile`:

```source.sh
export NPP_DIR=/path/to/npp_hello
```

To access ports 80 and 443 you need to be root.


## Troubleshooting

### Closed ports

For your own good, some cloud vendors (AWS being one of them) create instances with a very restricted security policy with only SSH port (22) open. You may need to edit that policy and add HTTP port you want to use, before AWS lets your browser in.

### Missing zlib

On some systems you may need to install zlib developer pack:

```source.sh
sudo yum install zlib-devel     # RH
sudo apt install libz-dev       # Ubuntu
```
