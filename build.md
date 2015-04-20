
Build from source.

## Install the Dependencies

Install the following dependencies before build the source code.

Required:

* C++11 compiler
* [cmake](http://www.cmake.org) 2.8.11 or newer
* [OpenGL](http://www.khronos.org) header and libraries, in Linux,
  Mesa 9.2 or newer
* [OpenImageIO](https://sites.google.com/site/openimageio/home) 1.1+
* [boost](http://www.boost.org) (system, filesystem, thread)
* [Freetype2](http://www.freetype.org)
* [GLM](http://glm.g-truc.net) 0.9.5+
* [Fontconfig](http://freedesktop.org/wiki/Software/fontconfig/)
* [GLFW](http://www.glfw.org) 3.1+

Optional:

* [Qt](http://www.qt-project.org) 5.x+
* [Opencv](http://www.opencv.org)
* [Doxygen](http://www.stack.nl/~dimitri/doxygen/) (to build api
  documentation)

### Install Dependencies in Mac OS X

The packages required above can be install through
[Homebrew](http://brew.sh):

```shell
$ brew install cmake openimageio boost freetype fontconfig
```

### Install Dependencies in Linux

#### Install Dependencies in ArchLinux

Use Pacman in ArchLinux:

```shell
$ sudo pacman -S cmake openimageio boost freetype fontconfig
```

#### Install Dependencies in Ubuntu

Use apt-get in Ubuntu:

Install git and C++ compiler:

```shell
$ sudo apt-get install git g++
```

Install packages required by BlendInt:

```shell
$ sudo apt-get install cmake libopenimageio-dev libboost-dev libboost-filesystem-dev libboost-system-dev libboost-thread-dev libfreetype6-dev libfontconfig1-dev mesa-common-dev libgl1-mesa-dev libglu1-mesa-dev
```

Install packages required by GLFW3.1:

```shell
$ sudo apt-get install libxrandr-dev libxinerama-dev libxi-dev libxcursor-dev
```

#### Install Dependencies in Fedora

Use yum in Fedora:

Install git and C++ compiler:

```shell
$ sudo yum install git gcc-c++
```

Install packages required by BlendInt:

```shell
$ sudo yum install cmake OpenImageIO-devel boost-devel freetype-devel fontconfig-devel mesa-libGL-devel mesa-libGLU-devel
```

Install packages required by GLFW3.1:

```shell
$ sudo yum install libXrandr-devel libXinerama-devel libXi-devel libXcursor-devel
```

## Get the Source

Use git to checkout the latest master:

```shell
$ git clone https://github.com/zhanggyb/BlendInt.git
```

If you want to compile the latest GLFW too, checkout the 'extern/glfw'
submodule:

```shell
$ git submodule update --init extern/glfw
```

> Note

> Not all Linux distribution (e.g. Ubuntu 14.04) provides GLFW 3.1+.
>
> You should allways checkout this submodule if you are using such distro,
> add a cmake option to build this submodule: -DWITH_BUILTIN_GLFW3=ON
> (this will also install glfw3 headers and binary library to
> CMAKE_INSTALL_PREFIX if you run *make install*)
>
> Otherwise, please install the correct GLFW manually.

If you want to build some demos too, checkout the 'demo' submodule:

```shell
$ git submodule update --init demo
```

If you want to compile unit test, checkout the 'test' submodule:

```shell
$ git submodule update --init test
```

To checkout all source code including submodules in one command:

```shell
$ git clone --recursive https://github.com/zhanggyb/BlendInt.git
```

## Cmake Configuration

Available cmake options:

````
-DCMAKE_BUILD_TYPE=[Debug|Release]

-DCMAKE_INSTALL_PREFIX=[base path to install BlendInt (default: /usr/local)]

-DBUILD_STATIC_LIBRARY		// Build static library instead of shared (default: OFF)
-DWITH_BUILTIN_GLFW3		// Build with built-in GLFW3.1 source (default: OFF)
-DWITH_BUILTIN_GLM			// Build with built-in GLM headers (default: OFF)
-DENABLE_OPENCV				// Enable OpenCV support (default: OFF)
-DWITH_GPERFTOOLS			// Build with Google perftools option (default: OFF)
-DWITH_GLFW3_DEMO			// Build GLFW3 demos (default: OFF)
-DWITH_UNIT_TEST			// Build unit test (default: OFF)
-DBUILD_DOCUMENTATION		// Use Doxygen to create the HTML based API documentation (default: OFF)
````

## Build

### Build the Library

```shell
$ cd <blendint dir>
$ mkdir build
$ cd build
$ cmake ..
$ make
```
### Build and Try the Demos

To build and run the demos, use additional cmake options:

```shell
$ cmake <source dir> -DWITH_GLFW3_DEMO=TRUE
```

To run a demo:

```shell
$ ./bin/tutorial01
```

### Build and Run Unit Tests

To build the unit test, add `-DWITH_UNIT_TEST=TRUE`:

```shell
$ cmake <source dir> -DWITH_UNIT_TEST=TRUE
```

To run the unit tests:

```shell
$ ./bin/test<class name>
```

## Installation

Install header files, binaries, html documentations with:

```shell
$ sudo make install
```

after build the source code.

By default it will install:
* header files to /usr/local/include/blendint
* install binary files to /usr/local/lib/libblendint.*
* data files to /usr/local/share/blendint

Use cmake option -DCMAKE_INSTALL_PREFIX="your folder" to change the destination.

To build static library, add cmake option:
`-DBUILD_STATIC_LIBRARY=TRUE` instead.
