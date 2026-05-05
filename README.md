[![CMake CI](https://github.com/Wartheree/lab07/actions/workflows/ci.yml/badge.svg)](https://github.com/Wartheree/lab07/actions/workflows/ci.yml)
## Отчёт к lab07
В рамках выполнения данной лабораторной работы мною были выполнены команды из tutorial с заменой устаревшего hunter на FetchContent:
1) Скопирован репозиторий из lab06.
2) В соответствие с tutorial были установлен hunter и изменён CMakeLists.txt, но в процессе сборки произошла ошибка, связанная с версией компилятора
```bash
------------------------------ ERROR -----------------------------
    https://hunter.readthedocs.io/en/latest/reference/errors/error.external.build.failed.html
------------------------------------------------------------------

CMake Error at /home/danila/.hunter/_Base/Download/Hunter/0.23.251/5659b15/Unpacked/cmake/modules/hunter_error_page.cmake:12 (message):
Call Stack (most recent call first):
  /home/danila/.hunter/_Base/Download/Hunter/0.23.251/5659b15/Unpacked/cmake/modules/hunter_fatal_error.cmake:20 (hunter_error_page)
  /home/danila/.hunter/_Base/Download/Hunter/0.23.251/5659b15/Unpacked/cmake/modules/hunter_download.cmake:623 (hunter_fatal_error)
  /home/danila/.hunter/_Base/Download/Hunter/0.23.251/5659b15/Unpacked/cmake/projects/GTest/hunter.cmake:291 (hunter_download)
  /home/danila/.hunter/_Base/Download/Hunter/0.23.251/5659b15/Unpacked/cmake/modules/hunter_add_package.cmake:62 (include)
  CMakeLists.txt:23 (hunter_add_package)


-- Configuring incomplete, errors occurred!
```
Мною было принято решение не мучиться с адаптацией устаревшего hunter, а попробовать подключить более современный FetchContent

3) Для этого в CMakeLists.txt были внесены следующие изменения:
```bash
$ git diff
diff --git a/CMakeLists.txt b/CMakeLists.txt
index 57997ae..1ce0b56 100644
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -4,6 +4,7 @@ set(CMAKE_CXX_STANDARD 11)
 set(CMAKE_CXX_STANDARD_REQUIRED ON)

 option(BUILD_EXAMPLES "Build examples" OFF)
+option(BUILD_TESTS "Build tests" ON)

 project(print)
 set(PRINT_VERSION_MAJOR 0)
@@ -33,12 +34,19 @@ if(BUILD_EXAMPLES)
   endforeach(EXAMPLE_SOURCE ${EXAMPLE_SOURCES})
 endif()

+include(FetchContent)
+FetchContent_Declare(
+    googletest
+    GIT_REPOSITORY https://github.com/google/googletest.git
+    GIT_TAG        v1.15.2
+)
+FetchContent_MakeAvailable(googletest)
+
 if(BUILD_TESTS)
   enable_testing()
-  add_subdirectory(third-party/gtest)
   file(GLOB ${PROJECT_NAME}_TEST_SOURCES tests/*.cpp)
   add_executable(check ${${PROJECT_NAME}_TEST_SOURCES})
-  target_link_libraries(check ${PROJECT_NAME} gtest_main)
+  target_link_libraries(check ${PROJECT_NAME} GTest::gtest_main)
   add_test(NAME check COMMAND check)
 endif()
```
4) Была произведена ручная сборка и запущен тест
```bash
$ cmake -H. -B_builds -DBUILD_TESTS=ON
CMake Deprecation Warning at CMakeLists.txt:1 (cmake_minimum_required):
  Compatibility with CMake < 3.10 will be removed from a future version of
  CMake.

  Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax
  to tell CMake that the project requires at least <min> but has been updated
  to work with policies introduced by <max> or earlier.


-- The C compiler identification is GNU 14.2.0
-- The CXX compiler identification is GNU 14.2.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE
-- Configuring done (18.0s)
-- Generating done (0.0s)
-- Build files have been written to: /home/danila/Wartheree/workspace/projects/lab07/_builds

$ cmake --build _builds
[  8%] Building CXX object CMakeFiles/print.dir/sources/print.cpp.o
[ 16%] Linking CXX static library libprint.a
[ 16%] Built target print
[ 25%] Building CXX object _deps/googletest-build/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[ 33%] Linking CXX static library ../../../lib/libgtest.a
[ 33%] Built target gtest
[ 41%] Building CXX object _deps/googletest-build/googletest/CMakeFiles/gtest_main.dir/src/gtest_main.cc.o
[ 50%] Linking CXX static library ../../../lib/libgtest_main.a
[ 50%] Built target gtest_main
[ 58%] Building CXX object CMakeFiles/check.dir/tests/test1.cpp.o
[ 66%] Linking CXX executable check
[ 66%] Built target check
[ 75%] Building CXX object _deps/googletest-build/googlemock/CMakeFiles/gmock.dir/src/gmock-all.cc.o
[ 83%] Linking CXX static library ../../../lib/libgmock.a
[ 83%] Built target gmock
[ 91%] Building CXX object _deps/googletest-build/googlemock/CMakeFiles/gmock_main.dir/src/gmock_main.cc.o
[100%] Linking CXX static library ../../../lib/libgmock_main.a
[100%] Built target gmock_main

$ cmake --build _builds --target test
Running tests...
Test project /home/danila/Wartheree/workspace/projects/lab07/_builds
    Start 1: check
1/1 Test #1: check ............................   Passed    0.01 sec

100% tests passed, 0 tests failed out of 1

Total Test time (real) =   0.02 sec
```
FetchContent успешно скачал и собрал GTest
```bash
$ ls -la _builds/_deps/
итого 20
drwxrwxr-x 5 danila danila 4096 мая  5 16:35 .
drwxrwxr-x 7 danila danila 4096 мая  5 16:39 ..
drwxrwxr-x 5 danila danila 4096 мая  5 16:36 googletest-build
drwxrwxr-x 8 danila danila 4096 мая  5 16:36 googletest-src
drwxrwxr-x 4 danila danila 4096 мая  5 16:35 googletest-subbuild
```
5) Написан demo и добавлен в CMakeLists.txt
```cpp
#include <print.hpp>

#include <cstdlib>

int main(int argc, char* argv[])
{
  const char* log_path = std::getenv("LOG_PATH");
  if (log_path == nullptr)
  {
    std::cerr << "undefined environment variable: LOG_PATH" << std::endl;
    return 1;
  }
  std::string text;
  while (std::cin >> text)
  {
    std::ofstream out{log_path, std::ios_base::app};
    print(text, out);
    out << std::endl;
  }
}
```

6) Подключён модуль polly и установлен clang

7) Через polly был запущен тест
```bash
Python version: 3.13
Build dir: /home/danila/Wartheree/workspace/projects/lab07/_builds/default
Execute command: [
  `which`
  `cmake`
]

[/home/danila/Wartheree/workspace/projects/lab07]> "which" "cmake"

/usr/bin/cmake
Execute command: [
  `cmake`
  `--version`
]

[/home/danila/Wartheree/workspace/projects/lab07]> "cmake" "--version"

cmake version 3.31.6

CMake suite maintained and supported by Kitware (kitware.com/cmake).
Execute command: [
  `cmake`
  `-H.`
  `-B/home/danila/Wartheree/workspace/projects/lab07/_builds/default`
  `-DCMAKE_TOOLCHAIN_FILE=/home/danila/Wartheree/workspace/projects/lab07/tools/polly/default.cmake`
]

[/home/danila/Wartheree/workspace/projects/lab07]> "cmake" "-H." "-B/home/danila/Wartheree/workspace/projects/lab07/_builds/default" "-DCMAKE_TOOLCHAIN_FILE=/home/danila/Wartheree/workspace/projects/lab07/tools/polly/default.cmake"

CMake Deprecation Warning at CMakeLists.txt:1 (cmake_minimum_required):
  Compatibility with CMake < 3.10 will be removed from a future version of
  CMake.

  Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax
  to tell CMake that the project requires at least <min> but has been updated
  to work with policies introduced by <max> or earlier.


-- [polly] Used toolchain: Default
-- The C compiler identification is GNU 14.2.0
-- The CXX compiler identification is GNU 14.2.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE
-- Configuring done (17.3s)
-- Generating done (0.0s)
-- Build files have been written to: /home/danila/Wartheree/workspace/projects/lab07/_builds/default
Execute command: [
  `cmake`
  `--build`
  `/home/danila/Wartheree/workspace/projects/lab07/_builds/default`
  `--`
]

[/home/danila/Wartheree/workspace/projects/lab07]> "cmake" "--build" "/home/danila/Wartheree/workspace/projects/lab07/_builds/default" "--"

[  7%] Building CXX object CMakeFiles/print.dir/sources/print.cpp.o
[ 14%] Linking CXX static library libprint.a
[ 14%] Built target print
[ 21%] Building CXX object _deps/googletest-build/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[ 28%] Linking CXX static library ../../../lib/libgtest.a
[ 28%] Built target gtest
[ 35%] Building CXX object _deps/googletest-build/googletest/CMakeFiles/gtest_main.dir/src/gtest_main.cc.o
[ 42%] Linking CXX static library ../../../lib/libgtest_main.a
[ 42%] Built target gtest_main
[ 50%] Building CXX object CMakeFiles/check.dir/tests/test1.cpp.o
[ 57%] Linking CXX executable check
[ 57%] Built target check
[ 64%] Building CXX object CMakeFiles/demo.dir/demo/main.cpp.o
[ 71%] Linking CXX executable demo
[ 71%] Built target demo
[ 78%] Building CXX object _deps/googletest-build/googlemock/CMakeFiles/gmock.dir/src/gmock-all.cc.o
[ 85%] Linking CXX static library ../../../lib/libgmock.a
[ 85%] Built target gmock
[ 92%] Building CXX object _deps/googletest-build/googlemock/CMakeFiles/gmock_main.dir/src/gmock_main.cc.o
[100%] Linking CXX static library ../../../lib/libgmock_main.a
[100%] Built target gmock_main
Run tests
Execute command: [
  `ctest`
]

[/home/danila/Wartheree/workspace/projects/lab07/_builds/default]> "ctest"

Test project /home/danila/Wartheree/workspace/projects/lab07/_builds/default
    Start 1: check
1/1 Test #1: check ............................   Passed    0.01 sec

100% tests passed, 0 tests failed out of 1

Total Test time (real) =   0.01 sec
-
Log saved: /home/danila/Wartheree/workspace/projects/lab07/_logs/polly/default/log.txt
-
Generate: 0:00:18.366124s
Build: 0:00:11.494042s
Test: 0:00:00.036848s
-
Total: 0:00:29.898056s
-
SUCCESS
```
8) Произведена сборка и установка в _install
```bash
$ tree _install/
_install/
└── default
    ├── bin
    │   └── demo
    ├── cmake
    │   ├── print-config.cmake
    │   └── print-config-noconfig.cmake
    ├── include
    │   ├── gmock
    │   │   ├── gmock-actions.h
    │   │   ├── gmock-cardinalities.h
    │   │   ├── gmock-function-mocker.h
    │   │   ├── gmock.h
    │   │   ├── gmock-matchers.h
    │   │   ├── gmock-more-actions.h
    │   │   ├── gmock-more-matchers.h
    │   │   ├── gmock-nice-strict.h
    │   │   ├── gmock-spec-builders.h
    │   │   └── internal
    │   │       ├── custom
    │   │       │   ├── gmock-generated-actions.h
    │   │       │   ├── gmock-matchers.h
    │   │       │   ├── gmock-port.h
    │   │       │   └── README.md
    │   │       ├── gmock-internal-utils.h
    │   │       ├── gmock-port.h
    │   │       └── gmock-pp.h
    │   ├── gtest
    │   │   ├── gtest-assertion-result.h
    │   │   ├── gtest-death-test.h
    │   │   ├── gtest.h
    │   │   ├── gtest-matchers.h
    │   │   ├── gtest-message.h
    │   │   ├── gtest-param-test.h
    │   │   ├── gtest_pred_impl.h
    │   │   ├── gtest-printers.h
    │   │   ├── gtest_prod.h
    │   │   ├── gtest-spi.h
    │   │   ├── gtest-test-part.h
    │   │   ├── gtest-typed-test.h
    │   │   └── internal
    │   │       ├── custom
    │   │       │   ├── gtest.h
    │   │       │   ├── gtest-port.h
    │   │       │   ├── gtest-printers.h
    │   │       │   └── README.md
    │   │       ├── gtest-death-test-internal.h
    │   │       ├── gtest-filepath.h
    │   │       ├── gtest-internal.h
    │   │       ├── gtest-param-util.h
    │   │       ├── gtest-port-arch.h
    │   │       ├── gtest-port.h
    │   │       ├── gtest-string.h
    │   │       └── gtest-type-util.h
    │   └── print.hpp
    └── lib
        ├── cmake
        │   └── GTest
        │       ├── GTestConfig.cmake
        │       ├── GTestConfigVersion.cmake
        │       ├── GTestTargets.cmake
        │       └── GTestTargets-noconfig.cmake
        ├── libgmock.a
        ├── libgmock_main.a
        ├── libgtest.a
        ├── libgtest_main.a
        ├── libprint.a
        └── pkgconfig
            ├── gmock_main.pc
            ├── gmock.pc
            ├── gtest_main.pc
            └── gtest.pc

15 directories, 57 files
```
9) Произведена успешная сборка на другом компиляторе (clang)
```bash
$ tools/polly/bin/polly.py --toolchain clang-cxx14
Python version: 3.13
Build dir: /home/danila/Wartheree/workspace/projects/lab07/_builds/clang-cxx14
Execute command: [
  `which`
  `cmake`
]

[/home/danila/Wartheree/workspace/projects/lab07]> "which" "cmake"

/usr/bin/cmake
Execute command: [
  `cmake`
  `--version`
]

[/home/danila/Wartheree/workspace/projects/lab07]> "cmake" "--version"

cmake version 3.31.6

CMake suite maintained and supported by Kitware (kitware.com/cmake).
Execute command: [
  `cmake`
  `-H.`
  `-B/home/danila/Wartheree/workspace/projects/lab07/_builds/clang-cxx14`
  `-GUnix Makefiles`
  `-DCMAKE_TOOLCHAIN_FILE=/home/danila/Wartheree/workspace/projects/lab07/tools/polly/clang-cxx14.cmake`
]

[/home/danila/Wartheree/workspace/projects/lab07]> "cmake" "-H." "-B/home/danila/Wartheree/workspace/projects/lab07/_builds/clang-cxx14" "-GUnix Makefiles" "-DCMAKE_TOOLCHAIN_FILE=/home/danila/Wartheree/workspace/projects/lab07/tools/polly/clang-cxx14.cmake"

CMake Deprecation Warning at CMakeLists.txt:1 (cmake_minimum_required):
  Compatibility with CMake < 3.10 will be removed from a future version of
  CMake.

  Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax
  to tell CMake that the project requires at least <min> but has been updated
  to work with policies introduced by <max> or earlier.


-- [polly] Used toolchain: clang / c++14 support
-- The C compiler identification is Clang 19.1.7
-- The CXX compiler identification is Clang 19.1.7
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/clang - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/clang++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE
-- Configuring done (18.6s)
-- Generating done (0.0s)
-- Build files have been written to: /home/danila/Wartheree/workspace/projects/lab07/_builds/clang-cxx14
Execute command: [
  `cmake`
  `--build`
  `/home/danila/Wartheree/workspace/projects/lab07/_builds/clang-cxx14`
  `--`
]

[/home/danila/Wartheree/workspace/projects/lab07]> "cmake" "--build" "/home/danila/Wartheree/workspace/projects/lab07/_builds/clang-cxx14" "--"

[  7%] Building CXX object CMakeFiles/print.dir/sources/print.cpp.o
[ 14%] Linking CXX static library libprint.a
[ 14%] Built target print
[ 21%] Building CXX object _deps/googletest-build/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[ 28%] Linking CXX static library ../../../lib/libgtest.a
[ 28%] Built target gtest
[ 35%] Building CXX object _deps/googletest-build/googletest/CMakeFiles/gtest_main.dir/src/gtest_main.cc.o
[ 42%] Linking CXX static library ../../../lib/libgtest_main.a
[ 42%] Built target gtest_main
[ 50%] Building CXX object CMakeFiles/check.dir/tests/test1.cpp.o
[ 57%] Linking CXX executable check
[ 57%] Built target check
[ 64%] Building CXX object CMakeFiles/demo.dir/demo/main.cpp.o
[ 71%] Linking CXX executable demo
[ 71%] Built target demo
[ 78%] Building CXX object _deps/googletest-build/googlemock/CMakeFiles/gmock.dir/src/gmock-all.cc.o
[ 85%] Linking CXX static library ../../../lib/libgmock.a
[ 85%] Built target gmock
[ 92%] Building CXX object _deps/googletest-build/googlemock/CMakeFiles/gmock_main.dir/src/gmock_main.cc.o
[100%] Linking CXX static library ../../../lib/libgmock_main.a
[100%] Built target gmock_main
-
Log saved: /home/danila/Wartheree/workspace/projects/lab07/_logs/polly/clang-cxx14/log.txt
-
Generate: 0:00:19.699707s
Build: 0:00:12.958822s
-
Total: 0:00:32.658718s
-
SUCCESS
```
