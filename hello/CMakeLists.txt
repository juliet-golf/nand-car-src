cmake_minimum_required(VERSION 3.16)
project(hello C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

add_executable(hello
    src/main.c
    src/hello.c
)

target_include_directories(hello PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

if(MINGW)
    target_compile_options(hello PRIVATE -Wall -Wextra)
endif()
