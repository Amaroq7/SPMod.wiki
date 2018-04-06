# Building SPMod on Windows
Instructions for building SPMod on Windows using MSVC.

## Requirements
- [Meson 0.44+](https://github.com/mesonbuild/meson/releases)
- Ninja (Bundled with meson)
- Git
- [Visual Studio Build Tools](http://landinghub.visualstudio.com/visual-cpp-build-tools)
## Prerequisites
1. Clone **SPMod** repository\
`git clone --recursive https://github.com/Amaroq7/SPMod.git`
2. Create folder inside **SPMod** repository called _build_
## Building
1. Run **x86 Native Tools Command Prompt for VS 2017**

2. Change dir to your SPMod build dir\
`cd <spmod_build_dir>`
3. Generate initial build files\
`meson .. .`
4. Set **plain** build\
`meson configure --buildtype plain`
5. **(Optional)** If you wish to build SPMod by linking it dynamically which results in smaller size\
**\*Warning\*** Requires to have **Microsoft Visual C++ Redistributable for Visual Studio 2017** installed\
default: **false**\
`meson configure -Ddynamic_link=true`
6. **(Optional)** To change build type to release\
default: **true** (debug)\
`meson configure -Dwindebug=false`
7. Check configuration\
`meson configure`
8. If everything's ok, build\
`ninja`