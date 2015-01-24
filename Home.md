# Welcome to the BlendInt wiki!

## Introduction

BlendInt is a lightweight C++ GUI toolkit for building cross-platform application with [Blender](http://www.blender.org)-like style, originally written for my own use.

BlendInt is under heavy development. Support cannot be guaranteed and it may not function as you expect. The API may also change at any time.

If you like BlendInt, please contribute your code to help this project.

BlendInt currently lives on [GitHub](https://github.com/zhanggyb/BlendInt).

## License

BlendInt is free software and licensed under under the GNU Library General
Public License (LGPL) v3, which can be found in the LICENSE file. The license is also included at the top of each source file.

BlendInt comes bundled with a number of dependencies, each with its own license:

* [CppEvents](http://code.google.com/p/cpp-events/) for
  sending/receiving events between objects, it's released under MIT
  License, developed by Nickolas V. Pohilets (pohil...@gmail.com).
* [GLFW](http://www.glfw.org) 3.1+ - used in some demos and unit tests, released under
  zlib/libpng license.
* [GLM](http://glm.g-truc.net) - a header only C++ mathematics library for graphics software
  based on the OpenGL Shading Language (GLSL) specification and
  released under the MIT license.
* [RapidXml](http://rapidxml.sourceforge.net/) - The author of RapidXml is Marcin Kalicinski, use of this
  software is granted under one of the following two licenses: boost
  software license or MIT license.

## Table of Contents

1. Overview
	- [What is BlendInt?](overview/what_is)
	- [Build the Source Code](overview/build)
    - [Known Issues](overview/known_issues)
    - [Roadmap](overview/roadmap)
2. Using BlendInt
	- [Hello World!](quick_guide/hello_world)
3. Programming Guide
	- Basic Class Diagram
	- Layout
    	- Draw
    	- Draw with OpenGL APIs
    	- Draw with Predefined Shaders
  	- [Use CppEvents](quick_guide/cpp_events)
  	- Process HID events from window system
  	- [Memory Management](quick_guide/memory_management)
  	- [MVC for ListView/TreeView](quick_guide/mvc)
 	- [Off-screen Render with FBO](quick_guide/fbo)
 	- [Write your custom Widget](quick_guide/write_your_widget)
 	- [Write your custom Container](quick_guide/write_your_container)
	- Themes
4. Code Documentation
	- IDE Setup
	- Code Layout
5. Reporting a Bug
6. FAQ
