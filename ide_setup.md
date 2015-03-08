You can use your favorite C++ editor or IDE for BlendInt development.

If you prefer an IDE for C++ development, the recommended IDE on each
platform:

- Mac OS X:
	- XCode -- powerful and convenient to debug and profile the code,
      but no refactor support for C++.
	- Eclipse CDT -- good for coding
- Linux:
	- Eclipse CDT

CMake provides several options to generate project files for different
IDEs.

Use:

```shell
$ cmake --help
```

to get a list of supported generators on your platform.

## Generate Eclipse CDT project

Use

```shell
$ cmake -G "Eclipse CDT4 - Unix Makefiles"
```

### Eclipse Setup in OS X

If you are using Eclipse CDT in OS X, there's a known bug in the
current CDT version:

> By default, the Eclipse CDT cannot recognize the OpenGL header files
> and always show unresolved inclusion warning. You can still build
> and run the project, but it's impossible to browse the functions or
> definitions from those "unresolved header files.

A workaround to fix this, is to make a soft link in
*/usr/local/include* to the OpenGL framework:

```shell
$ ln -s /System/Library/Frameworks/OpenGL.framework/Headers /usr/local/include/OpenGL
```

## Generate XCode project on OS X

Use

```shell
$ cmake -G "Xcode"
```
