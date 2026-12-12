cmake_minimum_required(VERSION 3.14)
project(cpp-calculator VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(calc_core src/parser.cpp)
target_include_directories(calc_core PUBLIC include)
if(MSVC)
  target_compile_options(calc_core PRIVATE /W4)
else()
  target_compile_options(calc_core PRIVATE -Wall -Wextra -Wpedantic)
endif()

add_executable(calculator src/main.cpp)
target_link_libraries(calculator PRIVATE calc_core)

enable_testing()
add_executable(test_parser tests/test_parser.cpp)
target_link_libraries(test_parser PRIVATE calc_core)
add_test(NAME parser COMMAND test_parser)
