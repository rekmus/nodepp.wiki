I assume that you know how to log in to your Linux. If not, and you're on Windows, like me, I recommend installing [PuTTY](https://www.putty.org/) and [WinSCP](https://winscp.net/eng/index.php).

I've managed to produce a **[step by step video tutorial](https://www.youtube.com/watch?v=OtatIkHQAzs)** on how to set Silgy Hello World up on a **free AWS EC2 instance**. It shows AWS part (creating an instance, assigning public IP address, connecting to it via WinSCP and PuTTY) as well as the below steps. Note, that Silgy evolved since the video had been made, so there are small differences: `src` directory was split between `src` and `lib` and starting script is now called `silgy`. Also, starting script now uses port 8080, so there's no need to run it with sudo.

### 1. Install C++ compiler

```source.sh
sudo yum install gcc-c++
```

### 2. Clone or unpack this repo to your project directory

**m** and **silgy** scripts must have executable flags:

```source.sh
cd <your-project-dir>/src
chmod u+x m
chmod u+x silgy
```

### 3. Compile

```source.sh
./m
```

### 4. Run in a developer mode

```source.sh
./silgy
```
That's it. Your app should now be online on the port 8080. To stop it, press Ctrl+C.

For a normal, 'no-hangup mode', there are scripts in [bin](https://github.com/silgy/silgy/tree/master/bin) directory: [silgystart](https://github.com/silgy/silgy/blob/master/bin/silgystart) and [silgystop](https://github.com/silgy/silgy/blob/master/bin/silgystop). Make sure you set $SILGYDIR in your environment or in those scripts, adding:

```source.sh
export SILGYDIR=<your-project-dir>
```

To access ports 80 and 443 you need to be root.

## Troubleshooting

### Closed ports

For your own good, some cloud vendors (AWS being one of them) create instances with a very restricted security policy with only SSH port (22) open. If you haven't done so, you need to edit that policy and add HTTP port you want to use, before AWS lets your browser in.

### Missing zlib

On some systems you may need to install zlib developer pack:

```source.sh
sudo yum install zlib-devel
```
