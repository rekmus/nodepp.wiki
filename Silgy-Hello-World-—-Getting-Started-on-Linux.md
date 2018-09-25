I assume that you know how to log in to your Linux. If not, and you're on Windows, like me, I recommend installing [PuTTY](https://www.putty.org/) and [WinSCP](https://winscp.net/eng/index.php).

I've managed to produce a **[step by step video tutorial](https://www.youtube.com/watch?v=OtatIkHQAzs)** on how to set Silgy Hello World up on a **free AWS EC2 instance**. It shows AWS part (creating an instance, assigning public IP address, connecting to it via WinSCP and PuTTY) as well as the below steps. Note, that Silgy has evolved since the video had been made, so there are small differences: `src` directory was split between `src` and `lib` and starting script is now called `silgy`.

### 0. Install C++ compiler
```source.sh
sudo yum install gcc-c++
```

### 1. In your $HOME, create a project directory, i.e. web:  
```source.sh
mkdir web
```

### 2. Set SILGYDIR environment variable to your project directory
If you use bash, that would be in .bash_profile in your home directory:
```source.sh
export SILGYDIR=/home/ec2-user/web
```
Then you need to either restart your shell session or execute above command.

### 3. Add SILGYDIR to sudoers
Without it *sudo* won't see it.
```source.sh
sudo visudo
```
then find the block starting with `Defaults    env_reset` and add the new line like this:
```
Defaults    env_keep += "SILGYDIR"
```
(If you don't know **vi** editor yet, here is a [cheat sheet](http://www.atmos.albany.edu/daes/atmclasses/atm350/vi_cheat_sheet.pdf).)

**Note: this step is required only if you want to listen to the port below 1024, i.e. standard HTTP port 80, or HTTPS 443.**

### 4. In your project directory, create some others:
```source.sh
cd web
mkdir src      # your application, mainly silgy_app.h, silgy_app.cpp and compilation script
mkdir lib      # Silgy library
mkdir bin      # executable(s), silgy.conf, blacklist.txt will be there
mkdir res      # static resources like pictures, html-s, robots.txt etc.
mkdir resmin   # resources to be minified (CSS and JS)
mkdir logs     # logs
```

### 5. Throw all the files from [src](https://github.com/silgy/silgy/tree/master/src) directory here to your src and the same for [lib](https://github.com/silgy/silgy/tree/master/lib).
If you are on Windows, click **Clone or download** button, then choose ZIP version, unpack it locally and copy content of `src` and `lib` to your instance — I use WinSCP for this.

Back to terminal window and **m** and **silgy** scripts must have executable flag turned on:
```source.sh
cd src
chmod u+x m
chmod u+x silgy
```

### 6. Compile:
```source.sh
./m
```

### 7. Run:
```source.sh
sudo ./silgy
```
That's it. Your app should now be online on the port 8080.

In a 'no-hung-up mode' you'll be able to exit terminal after starting the app:
```source.sh
sudo nohup ../bin/silgy_app 8080 &
```
or you can just use scripts provided in [bin](https://github.com/silgy/silgy/tree/master/bin) directory: [silgystart](https://github.com/silgy/silgy/blob/master/bin/silgystart) and [silgystop](https://github.com/silgy/silgy/blob/master/bin/silgystop).

There will also be a daemon mode in the near future.

### Note for Amazon Web Services (AWS) users
For your own good, fresh EC2 instances have a very restricted security policy with only SSH port (22) open. If you haven't done so, you need to edit that policy and add HTTP port you want to use, before AWS lets your browser in.
