# Building libc++ & libc++abi
Only follow these steps if you're willing to compile SPMod using **Clang**.
## Requirements
- Git
- CMake 3.4.3+
- Ninja
- Clang 5+
## Prerequisites
1. Clone **LLVM** repository\
`git clone -b release_60 https://github.com/llvm-mirror/llvm.git`

2. Clone **libc++** and **libc++abi** repositiories into _llvm/projects_\
`git clone -b release_60 https://github.com/llvm-mirror/libcxx.git`\
`git clone -b release_60 https://github.com/llvm-mirror/libcxxabi.git`

## Building
1. Create folder outside LLVM repository f.e. _build_ and enter it

2. Change compiler to Clang\
`export CC=clang CXX=clang++`\
**\*Notice\*** Some Linux distributions may have named clang differently by adding version as suffix, f.e.
`export CC=clang-5.0 CXX=clang++-5.0`
3. Create build files
```cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DLIBCXX_CXX_ABI=libcxxabi -DLIBCXX_CXX_ABI_INCLUDE_PATHS=../llvm/projects/libcxxabi/include -DLLVM_BUILD_32_BITS=ON -DLIBCXX_BUILD_32_BITS=ON -DCMAKE_SHARED_LINKER_FLAGS="-L./lib" ../llvm/```
4. Build **libc++abi**\
`ninja cxxabi`
5. Build **libc++**\
`ninja cxx`
6. Build **libc++experimental**\
`ninja cxx_experimental`
7. Files which will be needed to build SPMod are\
7.1. _build_/include/c++/v1\
7.2. _build_/lib/libc++abi.so.1.0\
7.3. _build_/lib/libc++.so.1.0\
7.4. _build_/lib/libc++abi.a\
7.4. _build_/lib/libc++.a\
7.5. _build_/lib/libc++experimental.a
8. Go to [here](https://github.com/Amaroq7/SPMod/wiki/Building-SPMod-(Linux)#clang).