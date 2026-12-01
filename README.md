# sandbox
This repository is a starting point for a physics and game engine that can load, run, and display various scenes.


## Installation

This project includes the SDL3 graphics library as submodules. To install with the submodules, run:
```
git clone --recurse-submodules https://github.com/Morenbarde/sandbox.git
cd sdl3-starter
```

## Usage
This repository is designed to be built with a CMake environment.

To generate makefiles, run:
```
cmake -B build
```

To build the project, run make in the build directory
```
cd build
make
```

The executable will be generated in the bin directory.
```
./bin/sandbox
```

If any files are added to the source directory, cmake needs to be run again to detect them. This can be done from the build directory.
```
cmake ..
```


