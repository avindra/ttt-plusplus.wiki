## Building

You need `cmake` and `make` installed (and the development packages for Qt).

To build the project, just run `make`.  (The executable will be built somewhere in the `build` folder.)

You can play the build with `make play`.

`make clean && make build && make play` is a good 1 liner to run after changing the source code.

## Native platform stack

Developing C++ apps with GUI's is still difficult and lacking in documentation. Thankfully, there are some well-documented frameworks such as Qt which ease this process and make your projects portable.

Historically speaking, in 2010 I chose [Qt](https://en.wikipedia.org/wiki/Qt_(software)) over wxWidgets because wx was incredibly difficult to set up and was painful to use. Qt was similarly a challenge to set up, but once it was set up, it was easy to use.

Qt was also relicensed to LGPL, which enabled me to use the framework free of charge.

## References

### CMake

CMake is often paired with Qt, but for someone who knows only C++, learning another build system is a great chore and often a roadblock. I found the following repos helpful in understanding how to use CMake with Qt:

 * More developed: https://github.com/giddie/qt-cmake-template
 * Ultra minimal: https://github.com/jasondegraw/Qt-CMake-HelloWorld

### Qt
 * `#include` cheatsheet http://osrf-distributions.s3.amazonaws.com/gazebo/api/dev/qt_8h.html
 * Install [qt-creator](https://www.qt.io/product/development-tools) (available [everywhere](https://repology.org/project/qtcreator/versions)) which can be used to edit [winmain.ui](https://github.com/avindra/ttt-plusplus/blob/src/Src/winmain.ui) which is the `QMainWindow` for the application.

## :warning: Legacy build info

This project was built using Visual Studio 2008, and set up using the statically linked 32-bit libraries for Qt 4. The [final Visual Studio 2008 codebase](https://github.com/avindra/ttt-plusplus/tree/9e9e823250697962dce8c8de5170f9c3f9d1db79) can be located using Git.

Nowadays, the build only runs on Linux w/ Qt5, but porting it back to Windows shouldn't be hard (few more lines in `CMakeLists`, referenced repos have good examples for Windows exes including icons).