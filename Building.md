### Dependencies

Programs used for Building:
* **cmake** 3.4 or greater
* **make** whichever version works
* a C++17 compiler 

This project relies on Magnum Engine. Which needs SDL2.

See Option A: https://doc.magnum.graphics/magnum/getting-started.html#getting-started-setup-subproject

Other dependencies are included as submodules in the 3rdparty folder.

TODO: put some specific windows instructions here

## Building

Make sure submodules are up to date.

```bash
# clone with --recurse-submodules
git clone --recurse-submodules https://github.com/TheOpenSpaceProgram/osp-magnum.git

# or init them if you forgot to do so
cd ./osp-magnum
git submodule init
git submodule update
```

Build using CMake, prefer not using a GUI for options to be set properly.

FIXME: `cmake .` might have to be run twice to properly configure

```bash
cmake .
make
```

### Using GLFW instead of SDL2

It's possible to use GLFW instead; but as of now, requires modifying files.
This can be automated later.

In src/OSPMagnum.h

```cpp
// change this
#include <Magnum/Platform/Sdl2Application.h>

// to this
#include <Magnum/Platform/GlfwApplication.h>
```

In 3rdparty/CMakeLists.txt

```cmake
# change this
SET(WITH_SDL2APPLICATION ON CACHE BOOL "" FORCE)

# to this
SET(WITH_GLFWAPPLICATION ON CACHE BOOL "" FORCE)
```

In src/CMakeLists.txt

```cmake
# change this
find_package(Magnum REQUIRED
    # ...
    Sdl2Application
    # ...
    )

# to this
find_package(Magnum REQUIRED
    # ...
    GlfwApplication
    # ...
    )
```

## Running

Executable is built into `bin/osp-magnum`. The executable should run in the bin directory, so file paths can correctly find the OSPData directory.

