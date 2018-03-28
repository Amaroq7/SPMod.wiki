# Building SPMod on Linux
Instructions for building SPMod on Linux using Clang and GCC.

## Requirements
- Meson 0.44+
- Ninja
- Git
- Compiler fully supporting C++17
  - Clang 5+
    - [libc++ & libc++abi](https://github.com/Amaroq7/SPMod/wiki/Building-libcxx-&-libcxxabi)
    - LLVM linker (optional)
  - GCC 7+
## Prerequisites
1. Clone **SPMod** repository\
`git clone --recursive https://github.com/Amaroq7/SPMod.git`
2. Create folder inside **SPMod** repository called _build_
## Building
### Clang
1. Place following files in _build_ directory
   - `libc++abi.so.1.0` and rename it to `libc++abi.so.1`
   - `libc++.so.1.0` and rename it to `libc++.so.1`
   - `libc++experimental.a`
   - `libc++abi.a`
   - `libc++.a`

2. Copy content of `<llvm_build_dir>/include/c++/v1` to `SPMod/include/llvm`
3. Enter _build_ directory
4. Generate initial build files\
`meson .. .`
5. Set C++17 and C11 standard\
`meson configure -Dcpp_std=c++17 -Dc_std=c11`
6. **(Optional)** If you wish to build SPMod by linking it dynamically which results in smaller size\
`meson configure -Ddynamic_link=true`
7. To change build type (plain, debug, debugoptimized, release, minsize)\
default: **debug**\
`meson configure -Dbuildtype=type` e.g. `meson configure -Dbuildtype=release`
8. Check configuration\
`meson configure`
9. If everything's ok, build\
`ninja`
### GCC
1. Enter _build_ directory

2. Generate initial build files\
`meson .. .`
3. Set C++17 and C11 standard\
`meson configure -Dcpp_std=c++17 -Dc_std=c11`
4. **(Optional)** If you wish to build SPMod by linking it dynamically which results in smaller size\
**\*Warning\*** `libgcc_s.so.1` and `libstdc++.so.6` are bundled with HLDS by default. If you enable this option they should be removed, it'll allow SPMod to be linked against system's ones. If you're not sure if your system has ones which support C++17 it'd better not change this option.\
`meson configure -Ddynamic_link=true`
5. To change build type (plain, debug, debugoptimized, release, minsize)\
default: **debug**\
`meson configure -Dbuildtype=type` e.g. `meson configure -Dbuildtype=release`
6. Check configuration\
`meson configure`
7. If everything's ok, build\
`ninja`