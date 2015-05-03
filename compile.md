## Compile with BlendInt

Here's a quick guide of how to compile your code with BlendInt.

Suppose the BlendInt was installed to `/usr/local`, and you want to compile the "Hello World" code in `main.cpp`.

```cpp
#include <blendint/gui/window.hpp>
#include <blendint/gui/message-box.hpp>

int main(int argc, char* argv[])
{
  using namespace BlendInt;

  if(Window::Initialize()) {

    Window win(240, 180, "Tutorial 01");

    MessageBox* message = new MessageBox("Hello World!",
                                         "Click the \"close\" button.");
    // 'message' will be destroyed when the window is closed.
    win.AddFrame(message);
    message->MoveTo(
        (win.size().width() - message->size().width()) / 2,
        (win.size().height() - message->size().height()) / 2);

    win.Exec();
    Window::Terminate();
  }

  return 0;
}
```

### In command

In OS X:

```shell
$ clang++ `pkg-config --cflags --libs blendint` main.cpp -o hello_world
```

In Linux:

```shell
$ g++ `pkg-config --cflags --libs blendint` main.cpp -o hello_world
```

### Use Xcode

1. Create a new Xcode project
2. Select "Command Line Tool" project
3. Select "C++" language
4. In project property page -> "Linking" -> "Other Linker Flags", fill in *"-lblendint -lboost_filesystem-mt -lboost_system-mt -lboost_thread-mt"*
5. In project property page -> "Search Paths" -> "Header Search Paths", add */usr/local/include*, */usr/local/include/blendint*, */usr/local/include/freetype2*
6. In project property page -> "Search Paths" -> "Library Search Paths", add */usr/local/lib*

### Use Eclipse
