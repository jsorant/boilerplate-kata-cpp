# Boilerplate to practice katas using C++ and GoogleTest

Uses C++23 and GoogleTest 1.18.0 (downloaded by CMake at configure time).

## Requirements

- CMake 3.28 or later
- A C++23 compiler (e.g. Apple clang 17, Clang 17+, GCC 13+)

## Setup CMake project

```
cmake -S . -B build
```

## Build

```
cmake --build build
```

## Run tests

```
cd build && ctest -V
```

## VSCode integration

- Install CMake Tools extension.
- In the bottom bar, there is the configured "Build" and "Run" commands (`Build [all]` and `Run CTest`)
- Click the run button (arrow like a "play" button).
