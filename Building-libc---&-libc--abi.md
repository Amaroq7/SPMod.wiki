# Building libc++ & libc++abi
## Why are they needed?
They're mandatory not to depend on GCC's `libstdc++` which is bundled with HLDS by default and doesn't support C++17 features required by SPMod. The other option is to remove it to use system's default one, but linux server editions usually don't have the latest software available, so there's no guarantee that it supports C++17 features.
## Requirements
- GIT
- CMake 3.4.3+
- Ninja
- Clang
## Building
1. Clone **LLVM** repository\
`git clone -b release_60 https://github.com/llvm-mirror/llvm.git`

2. Clone **libc++** and **libc++abi** repositiories into _llvm/projects_\
`git clone -b release_60 https://github.com/llvm-mirror/libcxx.git`\
`git clone -b release_60 https://github.com/llvm-mirror/libcxxabi.git`

3. Create folder outside LLVM repository f.e. _build_
4. Execute below command in _build_ folder
```CC=clang CXX=clang++ cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DLIBCXX_CXX_ABI=libcxxabi -DLIBCXX_CXX_ABI_INCLUDE_PATHS=../llvm/projects/libcxxabi/include -DLLVM_BUILD_32_BITS=ON -DLIBCXX_BUILD_32_BITS=ON -DCMAKE_SHARED_LINKER_FLAGS="-L./lib" ../llvm/```
It'll generate build files for us.
5. Build **libc++abi**\
`ninja cxxabi`
6. Build **libc++**\
`ninja cxx`
7. Build **libc++experimental**\
`ninja cxx_experimental`
8. Files which will be needed are\
8.1. _build_/include/c++/v1\
8.2. _build_/lib/libc++abi.so.1.0\
8.3. _build_/lib/libc++.so.1.0\
8.4. _build_/lib/libc++experimental.a