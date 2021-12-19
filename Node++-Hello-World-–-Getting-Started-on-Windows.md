### 0. Install C++ compiler

I recommend free, open source [MinGW](https://www.mingw-w64.org).

However, as MinGW installation may be confusing, I prepared a simple zip as a ready-to-go package.

See [Windows setup](https://nodepp.org/docs/windows_setup).

### 1. Create project folder

I.e. `C:\projects\hello`

### 2. Download Node++

On the [Node++ project's main page](https://github.com/rekmus/nodepp) click **Clone or download** button, then choose ZIP version, open it and unpack it to your folder.

### 3. Open a command line window

### 4. Go to your project folder (directory)

and then src:

```source.sh
cd \projects\hello\src
```

### 5. Compile:

```source.sh
m
```

### 6. Run:

```source.sh
t
```

### 7. Open browser and navigate to `localhost:8080`

You should see something like this:

<div align="center">
<img src="https://minishare.com/show?p=mbdOLtBE&i=2" width=745>
</div>

To stop, press Ctrl+C.

With `start` you can get back your console, however it's not real no-hangup mode as on Linux:

```source.sh
set NPP_DIR=C:\projects\hello
start /b %NPP_DIR%\bin\npp_app
```

You need to to keep the command line window open. To stop, press Ctrl+Break.
