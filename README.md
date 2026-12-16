# WTIde

WTIde is an IDE for the WT\* programming language (part of the
[WT\* framework](https://beda.dcs.fmph.uniba.sk/wtstar)), written in C++20 with
[Dear ImGui](https://github.com/ocornut/imgui), SDL2 and OpenGL. It provides a
dockable editing and debugging environment for WT\* programs, both as a native
desktop application on Linux and as a WebAssembly build for the browser via
Emscripten.

![WTIde screenshot](screenshot.png)

## Features

- Project file tree with create, rename, delete and multi-select
- Multiple editor panels with WT\* syntax highlighting (ImGuiColorTextEdit or Zep backends)
- Integrated debugger for the WT\* virtual machine: compile and run programs,
  step over/into/out, continue, conditional breakpoints and source-position tracking
- Variable viewer with array and parallel (`pardo`) thread support, plus a
  program/breakpoint analyzer
- Compiler output and program input/output panels
- Dockable ImGui interface with themes and desktop notifications
- Plugin-based architecture
- Native file dialogs via nativefiledialog-extended on desktop builds

# Installation

```bash
git clone https://github.com/fezjo/WTIde.git
cd WTIde
git submodule update --init --recursive
bash patches/patch.sh apply
```

# Build

## Dependencies:

- [clang](https://clang.llvm.org/)
- [cmake](https://cmake.org/)

## Process

```bash
cd lib/wtstar/src
make
make
cd ../../..

# for linux
mkdir build
cd build
cmake .. -DCMAKE_C_COMPILER=$(which clang) -DCMAKE_CXX_COMPILER=$(which clang++)
cmake --build .
# run aplication with ./WTIde

# for web
mkdir build_web
cd build_web
emcmake cmake .. -DCMAKE_C_COMPILER=$(which clang) -DCMAKE_CXX_COMPILER=$(which clang++) -DCMAKE_BUILD_TYPE=Release -DEMSCRIPTEN=on
cmake --build .
emrun ./WTIde.html
```

# Update

```bash
git pull
git submodule update --init --recursive
bash patches/patch.sh apply
```
