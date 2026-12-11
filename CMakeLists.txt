cmake_minimum_required(VERSION 3.13)
project(nisfetch VERSION 3.13.11 LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF) # -std=c11, as in install.sh

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()
set(CMAKE_C_FLAGS_RELEASE "-O2")

find_package(PNG REQUIRED)
find_package(GIF REQUIRED)
find_package(ZLIB REQUIRED)

add_executable(nisfetch src/nisfetch.c)

target_include_directories(nisfetch PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}/src
  ${GIF_INCLUDE_DIR})

target_compile_options(nisfetch PRIVATE -pipe -Wall -Wextra)

target_link_libraries(nisfetch PRIVATE
  m
  PNG::PNG
  ${GIF_LIBRARIES}
  ZLIB::ZLIB
  ${CMAKE_DL_LIBS})
