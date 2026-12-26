# 3. Compiler and libraries

The promise: install the app, press Run, it works. No second download to find, no path to set.

## What comes with the app

| Part                     | Job                                                  |
| ------------------------ | ---------------------------------------------------- |
| Clang and LLD            | Compile and link C and C++                           |
| libc++ and the C library | The standard libraries, the same C++ on every system |
| clangd                   | Completion, errors while typing, rename              |
| LLDB                     | The debugger                                         |
| CMake and Ninja          | Build projects                                       |

The app keeps them in its own folder, at one tested version, and updates them with itself. They never touch other compilers on the computer. The size of the installer isn't measured yet. We expect some hundreds of megabytes.

Is it the same Clang everywhere? Yes, so a warning on Windows is the same on a Mac.

### Windows

Complete, without Visual Studio. We build on [llvm-mingw](https://github.com/mstorsjo/llvm-mingw), a Clang toolchain that includes the Windows headers and makes normal Windows programs.

Its limit: ready-made C++ libraries that were built with Visual Studio don't fit it. Someone who needs those can pick Visual Studio's compiler in the settings, if it is installed.

### macOS

**Here one click can't be zero clicks.** Apple's headers may not be shipped inside other apps. On the first run the app opens [Apple's own installer](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools) (free, no account needed), waits for it and goes on by itself. The person only confirms.

### Linux

The app brings its own compiler and the system headers it needs, so no package has to be installed. Games also need the graphics driver of the system, which desktops normally have.

### Known traps, handled from the start

- Names with accents, spaces and very long paths
- Projects inside OneDrive, which locks files while it uploads
- "Permission denied" while linking, because the last run is still open: the app offers to stop it
- A stale build after a new compiler: the app cleans it by itself

## Libraries with one button

Today even CLion asks you to [set up vcpkg and edit the CMake file yourself](https://www.jetbrains.com/help/clion/package-management.html). Ours works like this:

1. You press **Add to project**.
2. The app downloads a build made for exactly this compiler and system, and checks its fingerprint.
3. It changes the project, adds the include and offers an example.
4. **Remove** takes all of it back.

The project notes the exact version, so it builds the same in a year or on another computer. A library is downloaded once, then works offline.

### Two sources, one search

**The popular ones, built by us.** We compile them on our own servers for the three systems and run a program with each before they appear. First list:

| For                  | Libraries                                                                |
| -------------------- | ------------------------------------------------------------------------ |
| Games and graphics   | raylib, SDL3 with image, sound and text, SFML, GLFW, Box2D, Jolt Physics |
| Windows with buttons | Dear ImGui, ImPlot, microui                                              |
| Math and science     | Eigen, GLM, OpenBLAS, KISS FFT                                           |
| Data and files       | SQLite, nlohmann/json, cJSON, zlib, libpng, stb, pugixml                 |
| Internet             | curl, OpenSSL, Asio                                                      |
| Every day            | fmt, spdlog, Boost, CLI11                                                |
| Neural networks      | KANN, ONNX Runtime                                                       |
| Sound                | miniaudio, TinySoundFont                                                 |
| Tests                | GoogleTest, Catch2, doctest, Unity                                       |
| Ours                 | plot, picture, sound, stats, soundfont, microui_raylib                   |

**The rest, through [vcpkg](https://vcpkg.io)**, Microsoft's open source collection of [more than 2,800 libraries](https://devblogs.microsoft.com/cppblog/whats-new-in-vcpkg-oct-2026/). These are compiled on your computer the first time, which can take minutes.

Not all of them will work with our Windows compiler, because vcpkg supports that kind (MinGW) [only through its community](https://learn.microsoft.com/en-us/vcpkg/users/platforms/mingw). We test which ones do and mark the others before you press the button.

### Licenses of libraries

The app shows each license before you add it. Some, such as FFTW and GSL (GPL), oblige you to publish your own program's source if you share it, so the app says that in one plain sentence.
