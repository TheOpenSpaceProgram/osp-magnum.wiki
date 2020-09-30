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

Build using CMake, make sure to build into a separate directory or it will not configure.

FIXME: `cmake .` might have to be run twice to properly configure

Remove the --parallel flag if you don't want 100% of your CPU to be used.

```bash
cmake -DCMAKE_BUILD_TYPE=Debug -B build
cmake --build build --parallel --config Debug
```

This will build the executable in `build/bin/osp-magnum`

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

Executable is built into `build/bin/osp-magnum`. The executable's working directory should be the `bin` directory (not `build/bin`), so file paths can correctly find the `OSPData` directory.

```bash
cd bin
../build/bin/osp-magnum
```

If there are problems with DPI scaling, then run with command line arguments `--magnum-dpi-scaling 1.0`

#### Running with Visual Studio

Running with VS takes a few steps to get working. VS by default will spread the binaries across several folders, separating Release and Debug builds, and will place the OSP binaries in a different place than the engine binaries. If the application crashes on startup, some .dll files may need to be copied to the OSP binaries (it will specify which one, e.g. newton.dll), and if the application runs but the game data is not being imported (e.g. no models), the VS working directory (`osp-magnum Properties > Configuration Properties > Debugging > Working Directory`) may need to be specified to point to the `/bin` folder so that the game can find the data files.