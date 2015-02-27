Welcome to the BlendInt wiki!

## Introduction

BlendInt is a lightweight C++ GUI toolkit for building cross-platform
application with [Blender](http://www.blender.org)-like style,
originally written for my own use.

**Please be noted that this project is under heavy
development. Support cannot be guaranteed and it may not function as
you expect. Besides, the Wiki page is under construction and the API
may also change at any time.**

BlendInt currently lives on
[GitHub](https://github.com/zhanggyb/BlendInt).

## License

BlendInt is free software and licensed under under the GNU Library
General Public License (LGPL) v3, which can be found in the LICENSE
file. The license is also included at the top of each source file.

BlendInt comes bundled with a number of dependencies, each with its
own license:

* [CppEvents](http://code.google.com/p/cpp-events/) for
  sending/receiving events between objects, it's released under MIT
  License, developed by Nickolas V. Pohilets (pohil...@gmail.com).
* [GLFW](http://www.glfw.org) 3.1+ - used in some demos and unit
  tests, released under zlib/libpng license.
* [GLM](http://glm.g-truc.net) - a header only C++ mathematics library
  for graphics software based on the OpenGL Shading Language (GLSL)
  specification and released under the MIT license.
* [RapidXml](http://rapidxml.sourceforge.net/) - The author of
  RapidXml is Marcin Kalicinski, use of this software is granted under
  one of the following two licenses: boost software license or MIT
  license.

## The Motivation

I love open-source software, all of them are cross-platform and I am
using many of them on different platforms (Linux and OS X) every
day. (Thanks to every OSS developer!!!)

Most cross-platform software are based on Gtk+ or Qt for GUI. But
sometimes I'm not satisfied: for example, GIMP works very well in
Linux, even in a low-end notebook, but it does not provide the same
look and feel in my Mac (a high-end iMac 2013-late model).

There is one impressed me very much:
[Blender](http://www.blender.org), a free and open source 3D animation
suite. It runs equally well on Linux, Windows and Mac. Its interface
uses OpenGL to provide a consistent experience. So I decided to
develop a simple C++ GUI toolkit in the same way.

I didn't just copy the interface code from Blender. Actually it's
impossible, these code are embedded in Blender to support Blender's
DNA data structure, and written in C. But I use the same icon and
color scheme currently. :)

There're advantages and disadvantages in this toolkit:

- Advantages
	+ It provides another way to develop graphical application, you
      can use the built-in GLFW support to create window in different
      OS, or integrate in other toolkit which can create an OpenGL
      context.
	+ It provides same look and feel in different OS, because all UI
      elements are drawing with OpenGL API.
	+ Better performance comes with better graphic card.
  + Share buffer with OpenCL.
	+ TBD
- Disadvantage
	+ Depends on H/W, this toolkit need OpenGL 3.3+ API support, it
      cannot run or has bad performance on low-end GPU.
	+ Slow launching. You have to make sure the OpenGL context is
      created first, and it takes some time to load resources
      (e.g. shaders).
	+ No input method support. (currently, it should be fixed but need
      interaction with the native window system)
	+ When programming, you have to consider when should send a
      refresh request to the OpenGL window manully. (See the programming
      guide page).
	+ TBD

If you like this idea, please help me on the code, doc, or just give
me a comment.
