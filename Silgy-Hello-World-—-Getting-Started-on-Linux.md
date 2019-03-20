I assume that you know how to log in to your Linux. If not, and you're on Windows, like me, I recommend installing [PuTTY](https://www.putty.org/) and [WinSCP](https://winscp.net/eng/index.php).

I've managed to produce a **[step by step video tutorial](https://www.youtube.com/watch?v=OtatIkHQAzs)** on how to set Silgy Hello World up on a **free AWS EC2 instance**. It shows AWS part (creating an instance, assigning public IP address, connecting to it via WinSCP and PuTTY) as well as the below steps. Note, that Silgy evolved since the video had been made, so there are small differences: `src` directory was split between `src` and `lib` and starting script is now called `silgy`. Also, starting script now uses port 8080, so there's no need to run it with sudo.

### 0. Install C++ compiler
```source.sh
sudo yum install gcc-c++
```

### 1. In your $HOME, create a project directory, i.e. web:  
```source.sh
mkdir web
```

### 2. Unpack all the files from this repo to your project directory. On Windows, you can click **Clone or download** button, then ZIP version, unpack it locally and copy everything to your instance — I use WinSCP for this.

Back to terminal window and **m** and **silgy** scripts must have executable flag turned on:
```source.sh
cd src
chmod u+x m
chmod u+x silgy
```

### 3. Compile:
```source.sh
./m
```

### 4. Run:
```source.sh
./silgy
```
That's it. Your app should now be online on the port 8080. To stop it, press Ctrl+C.

In a 'no-hangup mode' you'll be able to exit terminal after starting the app:
```source.sh
nohup ../bin/silgy_app 8080 &
```
or you can just use scripts provided in [bin](https://github.com/silgy/silgy/tree/master/bin) directory: [silgystart](https://github.com/silgy/silgy/blob/master/bin/silgystart) and [silgystop](https://github.com/silgy/silgy/blob/master/bin/silgystop).

### Note for Amazon Web Services (AWS) users
For your own good, fresh EC2 instances have a very restricted security policy with only SSH port (22) open. If you haven't done so, you need to edit that policy and add HTTP port you want to use, before AWS lets your browser in.
