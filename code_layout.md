
## Code Layout

```shell
.
├── CMakeLists.txt                # the top-level cmake configuration
├── LICENSE                       # the license file
├── README.md                     # project readme
├── cmake                         # cmake modules
│   └── Modules
├── config.hpp.in                 # project configure file
├── configure                     # temporary script to store cmake options
├── demo                          # demo submodule
├── doc                           # documentation
├── editor                        # the UI editor
├── extern                        # external source
│   ├── glfw                      # submodule of GLFW current master
│   ├── glm                       # GLM headers
│   └── rapidxml                  # RapidXML headers
├── intern
│   └── blendint
│       ├── include
│       │   └── blendint
│       │       ├── core
│       │       ├── cppevents
│       │       ├── font
│       │       ├── gui
│       │       ├── opengl
│       │       └── stock
│       └── source
│           ├── CMakeLists.txt
│           ├── core
│           ├── cppevents
│           ├── font
│           ├── gui
│           ├── opengl
│           └── stock
├── release
│   └── datafiles
│       ├── blender_icons16.png   # icon files from blender project
│       ├── blender_icons32.png   # icon files from blender project
│       └── cursors
└── test                          # test submodule
    ├── CMakeLists.txt
    ├── README.md
    ├── gtest
    ├── script
    └── unit
```
