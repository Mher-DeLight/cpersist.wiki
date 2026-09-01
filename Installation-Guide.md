> [!WARNING]
> This page is Work-in-Progress.
# Installation Guide
## Quick Installation (Recommended for Linux)
Go to the top level of your repository, where `include/` is, and run this command:
```bash
curl -fsSL https://raw.githubusercontent.com/Mher-DeLight/cpersist/main/install.sh | sh
```
Then add the lines that the output tells you to add to your CMakeLists.txt, which are:
```cmake
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
```
before you define your target, and:
```cmake
find_package(OpenSSL REQUIRED)
target_link_libraries(your_cmake_target PRIVATE ${CMAKE_SOURCE_DIR}/include/cpersist/src/cpersist.a OpenSSL::SSL OpenSSL::Crypto)
target_include_directories(your_cmake_target PRIVATE ${CMAKE_SOURCE_DIR}/include/cpersist/include)
```
after you define your target.

> [!NOTE]
> This method currently only supports x86-64 Linux only.

## Latest Release
Download the `.tar.gz` that was attached to the release. In your CMake directory, make sure you have a folder called `include/`. Inside that folder, create another folder called `cpersist/` and export the `.tar.gz` there. Then, add the following in your CMakeLists.txt:
```cmake
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(OpenSSL REQUIRED)

target_link_libraries(your_cmake_target PRIVATE ${CMAKE_SOURCE_DIR}/include/cpersist/src/cpersist.a OpenSSL::SSL OpenSSL::Crypto)
target_include_directories(your_cmake_target PRIVATE ${CMAKE_SOURCE_DIR}/include/cpersist/include)
```
## Install from Head (Recommended for non-Linux Operating Systems)
Installing from Head will get you the latest updates, but it might have unstable changes that might be unsupported in future releases or commits.

To install from Head, go to your project directory, and make sure you have `include/`. Then inside that folder, run:
```bash
git clone https://www.github.com/Mher-DeLight/cpersist
```
Then go to your project's CMakeLists.txt, which is on the same level as the top-level `include/` and add:
```cmake
add_subdirectory(include/cpersist)
target_link_libraries(your_cmake_target PRIVATE cpersist
```

## Including
In your C++ file, you can do:
```cpp
#include <cpersist.h>
```
Then you can use cpersist.

***

← [Home](https://github.com/Mher-DeLight/cpersist/wiki) · [Files and Buffers](https://github.com/Mher-DeLight/cpersist/wiki/Files-and-Buffers) →