# Introduction

`clidoc v0.2` support codgen of C++11 and Python(2/3 compatible). 

For C++11 user, finding and linking `clidoc` using CMake is easy. Hence, `clidoc` provides two ways of integrating user defined `doc`(command-line program synopsis) and user defined program, by exploiting the power of CMake.

For Python user, `clidoc` could generate a `.py` file for input argument processing.

This doc presents several demos for C++11/Python codgen demonstration.

# Placing `clidoc` in your CMake project

A demo presenting the usage of `clidoc` would be presented as follow. First of all, a CMake project is created, and the directory of `clidoc` is placed in the project:

```
➜  demo tree -L 1
.
├── CMakeLists.txt
└── clidoc

2 directories, 1 file
```

Thereafter, an example of `doc` is created:

```
# file `example_doc`.
Usage:
  example --hello-world
  example --output-file=<filename>
  example -n <names>...

Options:
  -n <names>  # bind -n with <names>
```

`example_doc` says that there is a program, named `example`, can be invoked by user with three kinds of input arguments:

* One with the form of `path/to/example --hello-world`
* Or with the form of `path/to/example --output-file=test.cc`
* Or with the form of `path/to/example -n one or more arguments`.

`example_doc` would be analysed by `clidoc`, but before that, we should create a `main.cc` for generating the program `example`:

```c++
// main.cc
#include <iostream>
#include "clidoc/cpp11.h"

int main(int argc, char *argv[]) {
  clidoc::ParseArguments(argc, argv);

  std::cout << std::boolalpha
            << "--hello-world: "
            << clidoc::boolean_outcome["--hello-world"]
            << std::endl;

  std::cout << "--output-file: "
            << clidoc::string_outcome["--output-file"]
            << std::endl;

  std::cout << "-n: ";
  for (const auto &value : clidoc::string_list_outcome["-n"]) {
    std::cout << value << " ";
  }
  std::cout << std::endl;
}
```

where `#include "clidoc/cpp11.h"` includes predefined C++11 interface of `clidoc`. `clidoc::ParseArguments(argc, argv);` would analyse input arguments and store the result into three `std::map` variable: `clidoc::boolean_outcome`, `clidoc::string_outcome` and `clidoc::string_list_outcome`.

Furthermore, we need to make connection between `example_doc` and `main.cc`. It's pretty easy to do that in CMake, by a  function `clidoc_cpp11_handler`:

```cmake
cmake_minimum_required (VERSION 2.8)
project (demo CXX)

set (CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -O2 -std=c++11")

add_subdirectory (clidoc)
include_directories (${CLIDOC_CPP11_INCLUDE_PATHS})

add_executable (example main.cc)
clidoc_cpp11_handler (example ${demo_SOURCE_DIR}/example_doc)
```

And then, use following command to compile the demo:

```
➜  demo tree -L 1
.
├── CMakeLists.txt
├── clidoc
├── example_doc
└── main.cc

1 directory, 3 files
➜  demo mkdir build       
➜  demo cd build 
➜  build cmake ..
-- The CXX compiler identification is AppleClang 6.0.0.6000056
...
-- Configuring done
-- Generating done
-- Build files have been written to: /Users/haoxun/Project/demo/build
➜  build make
Scanning dependencies of target clidoc_code_gen_logic
[  3%] Building CXX object clidoc/src/cpp11/CMakeFiles/clidoc_code_gen_logic.dir/code_gen_logic.cc.o
Linking CXX static library libclidoc_code_gen_logic.a
[  3%] Built target clidoc_code_gen_logic
...
[ 34%] Generating example_doc-cpp11.cc
Scanning dependencies of target example_doc
[ 37%] Building CXX object CMakeFiles/example_doc.dir/example_doc-cpp11.cc.o
Linking CXX static library libexample_doc.a
...
➜  build ls
CMakeCache.txt       Makefile             cmake_install.cmake  example_doc-cpp11.cc
CMakeFiles           clidoc               example              libexample_doc.a
```

Finally, run the `example`:

```
➜  build ./example 
Usage:
  example --hello-world
  example --output-file=<filename>
  example -n <names>...

Options:
  -n <names>  bind -n with <names>

➜  build ./example --hello-world
--hello-world: true
--output-file: 
-n: 
➜  build ./example --output-file=test.cc  
--hello-world: false
--output-file: test.cc
-n: 
➜  build ./example -n a b c d e
--hello-world: false
--output-file: 
-n: a b c d e 
➜  build ./example --error-case
Usage:
  example --hello-world
  example --output-file=<filename>
  example -n <names>...

Options:
  -n <names>  bind -n with <names>


```

# Generate a C++11 CMake project

As an alternative, `clidoc` could generate an CMake project for user defined `doc`, by passing specific arguments to program `clidoc_main`.

Here's the instruction to build `clidoc_main`:

1. `cd clidoc; mkdir build`: create `build` directory in the root directory of `clidoc`.
2. `cd build`: change pwd to `build`.
3. `cmake ..`: generate makefiles by invoking `cmake`.
4. `make`: compile `clidoc`.
5. `cd src`: program `clidoc_main` is in `src`.
6. `./clidoc_main`: prints synopsis(help information) of `clidoc_main`.

Log of building process:

```
➜  Project cd clidoc
➜  clidoc mkdir build
➜  clidoc cd build 
➜  build cmake ..
-- The CXX compiler identification is AppleClang 6.1.0.6020049
-- Check for working CXX compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++
-- Check for working CXX compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Boost version: 1.58.0
-- Found the following Boost libraries:
--   system
--   filesystem
-- The C compiler identification is AppleClang 6.1.0.6020049
-- Check for working C compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/cc
-- Check for working C compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Found PythonInterp: /usr/bin/python (found version "2.7.6") 
-- Looking for include file pthread.h
-- Looking for include file pthread.h - found
-- Looking for pthread_create
-- Looking for pthread_create - found
-- Found Threads: TRUE  
-- Found GTest: gtest  
-- Configuring done
-- Generating done
-- Build files have been written to: /Users/haoxun/Project/clidoc/build
➜  build make     
Scanning dependencies of target gtest
[  2%] Building CXX object lib/gtest-1.7.0/CMakeFiles/gtest.dir/src/gtest-all.cc.o
Linking CXX static library libgtest.a
[  2%] Built target gtest
Scanning dependencies of target gtest_main
[  4%] Building CXX object lib/gtest-1.7.0/CMakeFiles/gtest_main.dir/src/gtest_main.cc.o
Linking CXX static library libgtest_main.a
[  4%] Built target gtest_main
Scanning dependencies of target main_doc_argv_processor
[  6%] Building CXX object src/clidoc_main_doc/CMakeFiles/main_doc_argv_processor.dir/src/argv_processor.cc.o
Linking CXX static library libmain_doc_argv_processor.a
[  6%] Built target main_doc_argv_processor
Scanning dependencies of target clidoc_filesystem
[  8%] Building CXX object src/codegen/CMakeFiles/clidoc_filesystem.dir/filesystem.cc.o
Linking CXX static library libclidoc_filesystem.a
[  8%] Built target clidoc_filesystem
Scanning dependencies of target clidoc_python_codegen
[ 10%] Building CXX object src/codegen/CMakeFiles/clidoc_python_codegen.dir/python_codegen.cc.o
Linking CXX static library libclidoc_python_codegen.a
[ 10%] Built target clidoc_python_codegen
Scanning dependencies of target clidoc_cpp11_codegen
...
➜  build cd src 
➜  src ./clidoc_main
Usage:
  clidoc_main --mode|-m <mode> <doc_name> <output_hint>
  clidoc_main --list-mode
  clidoc_main --debug <doc_name>

Options:
  --mode=<mode>, -m <mode>  Set mode of code gen.
  <doc_name>                The filename of user defined doc.
  <output_hint>             A string to guide code gen.
  --list-mode               List avaliable modes.
  --debug                   List information for debug.

```

By setting the codegen mode to `cpp11_cmake_project` and passing the path of user defined `doc`, `clidoc_main` could generate a dedicated CMake project:

```
➜  src ./clidoc_main -m cpp11_cmake_project ~/Project/example/example_doc example_lib
➜  src cd example_lib 
➜  example_lib ls
CMakeLists.txt include        src
```

Afterwards, move generated `example_lib` directory to an cmake project. Here we reuse the one defined in above section. Currently the project contains:

```
➜  example tree -L 2
.
├── example_doc
├── example_lib
│   ├── CMakeLists.txt
│   ├── include
│   └── src
└── main.cc

3 directories, 3 files
```

And create a `CMakeLists.txt` file:

```cmake
cmake_minimum_required (VERSION 2.8)
project (demo CXX)

set (CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -O2 -std=c++11")

add_subdirectory (example_lib)
include_directories (example_lib/include)

add_executable (example main.cc)
target_link_libraries (example clidoc_cpp11)
```

Finally, it's the time to build it:

```
➜  example mkdir build
➜  example cd build 
➜  build cmake ..
-- The CXX compiler identification is AppleClang 6.1.0.6020049
-- Check for working CXX compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++
-- Check for working CXX compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Configuring done
-- Generating done
-- Build files have been written to: /Users/haoxun/Project/example/build
➜  build make
Scanning dependencies of target clidoc_codegen
[ 16%] Building CXX object example_lib/CMakeFiles/clidoc_codegen.dir/src/codegen.cc.o
Linking CXX static library libclidoc_codegen.a
[ 16%] Built target clidoc_codegen
Scanning dependencies of target clidoc_argv_processor
[ 33%] Building CXX object example_lib/CMakeFiles/clidoc_argv_processor.dir/src/argv_processor.cc.o
Linking CXX static library libclidoc_argv_processor.a
[ 33%] Built target clidoc_argv_processor
Scanning dependencies of target clidoc_match_logic
[ 50%] Building CXX object example_lib/CMakeFiles/clidoc_match_logic.dir/src/match_logic.cc.o
Linking CXX static library libclidoc_match_logic.a
[ 50%] Built target clidoc_match_logic
Scanning dependencies of target clidoc_smart_ptr_interface
[ 66%] Building CXX object example_lib/CMakeFiles/clidoc_smart_ptr_interface.dir/src/smart_ptr_interface.cc.o
Linking CXX static library libclidoc_smart_ptr_interface.a
[ 66%] Built target clidoc_smart_ptr_interface
Scanning dependencies of target clidoc_cpp11
[ 83%] Building CXX object example_lib/CMakeFiles/clidoc_cpp11.dir/src/cpp11.cc.o
Linking CXX static library libclidoc_cpp11.a
[ 83%] Built target clidoc_cpp11
Scanning dependencies of target example
[100%] Building CXX object CMakeFiles/example.dir/main.cc.o
Linking CXX executable example
[100%] Built target example
➜  build ./example
Usage:
  example --hello-world
  example --output-file=<filename>
  example -n <names>...

Options:
  -n <names>  bind -n with <names>
```

# Generate a .py file

By setting the codegen mode to `python` and passing the path of user defined `doc`, `clidoc_main` could generate a dedicated .py file:

```
➜  src ./clidoc_main -m python ~/Project/example/example_doc example.py
```

Generated `.py` file can be imported and use directly, without further configuration:

```python
➜  src python
Python 2.7.6 (default, Sep  9 2014, 15:04:36) 
[GCC 4.2.1 Compatible Apple LLVM 6.0 (clang-600.0.39)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> from example import clidoc
>>> argv = ['example', '--hello-world']
>>> clidoc(argv)
{u'--hello-world': True, u'-n': [], u'--output-file': u''}
>>> argv = ['example', '--output-file', 'filename']
>>> clidoc(argv)
{u'--hello-world': False, u'-n': [], u'--output-file': u'filename'}
>>> argv = ['example', '--output-file=filename']
>>> clidoc(argv)
{u'--hello-world': False, u'-n': [], u'--output-file': u'filename'}
>>> argv = ['example', '-n', 'a', 'b', 'c']
>>> clidoc(argv)
{u'--hello-world': False, u'-n': [u'a', u'b', u'c'], u'--output-file': u''}
>>> argv = ['example', '-n', 'a', '-n', 'b', '-n', 'c']
>>> clidoc(argv)
{u'--hello-world': False, u'-n': [u'a', u'b', u'c'], u'--output-file': u''}
>>> argv = ['example', '-n', 'a,b,c']
>>> clidoc(argv)
{u'--hello-world': False, u'-n': [u'a', u'b', u'c'], u'--output-file': u''}
```