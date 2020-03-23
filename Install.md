## Requirements ##
Binaries:
- A C++17 compiler (ex: g++-9)
- CMake 3.16 or later

Libraries:
- Google Test 1.10 or later (only for testing)

## Quick Install ##
## Quick Install ##
There is a cmake script at the root of the project which builds the library in *Release* mode and install it (default options are used).
```
cd /path/to/strn
cmake -P cmake_quick_install.cmake
```
Use the following to quickly install a different mode.
```
cmake -DCMAKE_BUILD_TYPE=Debug -P cmake_quick_install.cmake
```

## Custom Install ##
### Build ###
```
mkdir build
cd build
cmake /path/to/strn
make
```

### Install ###
`make install`

## Create a package ##
`cpack`
