# C++ CMake Starter

A minimal C++17 repository configured with CMake, CTest, and GitHub Actions CI.

## Prerequisites

- CMake (3.20+)
- A C++17 compatible compiler (GCC, Clang, or MSVC)

## Build & Run

```bash
# Configure and build
cmake -S . -B build
cmake --build build

# Run the main executable
./build/app
```

## Run Tests

```bash
ctest --test-dir build --output-on-failure
```
