cmake_minimum_required(VERSION 3.20)

file(READ "${CMAKE_SOURCE_DIR}/VERSION" VER_RAW)
string(STRIP ${VER_RAW} HYPRLANG_VERSION)

project(
  hyprlang
  VERSION ${HYPRLANG_VERSION}
  DESCRIPTION "A library to parse hypr config files")

option(BUILD_SHARED_LIBS "Build shared libraries" ON)

include(CTest)
include(GNUInstallDirs)

set(PREFIX ${CMAKE_INSTALL_PREFIX})
set(INCLUDE ${CMAKE_INSTALL_FULL_INCLUDEDIR})
set(LIBDIR ${CMAKE_INSTALL_FULL_LIBDIR})

add_compile_definitions($<$<CONFIG:Debug>:HYPRLAND_DEBUG>)
add_compile_options($<$<NOT:$<CONFIG:Debug>>:-O3>)

add_compile_definitions(HYPRLANG_INTERNAL)

set(CMAKE_CXX_STANDARD 23)
add_compile_options(
  -Wall
  -Wextra
  -Wpedantic
  -Wno-unused-parameter
  -Wno-missing-field-initializers)
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

find_package(PkgConfig REQUIRED)

set(PKGCONF_DEPS_PRIVATE "hyprutils >= 0.7.1")
pkg_check_modules(deps REQUIRED IMPORTED_TARGET ${PKGCONF_DEPS_PRIVATE})

list(JOIN PKGCONF_DEPS_PRIVATE ", " PKGCONF_DEPS_PRIVATE_STR)
configure_file(hyprlang.pc.in hyprlang.pc @ONLY)

file(GLOB_RECURSE SRCFILES CONFIGURE_DEPENDS "src/*.cpp" "include/hyprlang.hpp")

add_library(hyprlang ${SRCFILES})
target_include_directories(
  hyprlang
  PUBLIC "./include"
  PRIVATE "./src")
set_target_properties(
  hyprlang
  PROPERTIES VERSION ${HYPRLANG_VERSION}
             SOVERSION 2
             PUBLIC_HEADER include/hyprlang.hpp)

target_link_libraries(hyprlang PkgConfig::deps)

# Bind our own calls to our own functions. Otherwise a host exporting a symbol
# with the same name would interpose it.
target_link_options(hyprlang PRIVATE -Wl,-Bsymbolic-functions)

add_library(hypr::hyprlang ALIAS hyprlang)
install(TARGETS hyprlang)

# tests
if(BUILD_TESTING)
  add_custom_target(tests)

  add_executable(hyprlang_test "tests/parse/main.cpp")
  target_link_libraries(hyprlang_test PRIVATE hypr::hyprlang)
  add_test(
    NAME "Parsing"
    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}/tests
    COMMAND hyprlang_test "parse")
  add_dependencies(tests hyprlang_test)

  add_executable(hyprlang_fuzz "tests/fuzz/main.cpp")
  target_link_libraries(hyprlang_fuzz PRIVATE hypr::hyprlang)
  add_test(
    NAME "Fuzz"
    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}/tests
    COMMAND hyprlang_fuzz "fuzz")
  add_dependencies(tests hyprlang_fuzz)
endif()

# Installation
install(
  TARGETS hyprlang
  PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR})
install(FILES ${CMAKE_BINARY_DIR}/hyprlang.pc
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/pkgconfig)
