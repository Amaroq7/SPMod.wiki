# Building SPMod (Linux)
## Requirements
- [libc++ & libc++abi](https://github.com/Amaroq7/SPMod/wiki/Building-libcxx-&-libcxxabi)
- Meson 0.36+
- Ninja
- Clang 5.0+ (GCC will be supported in the future)
- LLVM linker (optional)
## Building
1. Clone **SPMod** repository\
`git clone --recursive https://github.com/Amaroq7/SPMod.git`
2. Create folder inside **SPMod** repository called _build_
3. Place following files in _build_ directory
   - `libc++abi.so.1.0` and rename it to `libc++abi.so.1`
   - `libc++.so.1.0` and rename it to `libc++.so.1`
   - `libc++experimental.a`
4. Copy content of `<llvm_build_dir>/include/c++/v1` to `spmod/include/llvm`
5. Type `meson . build` in **SPMod**'s root directory
6. Enter build directory and type `ninja`