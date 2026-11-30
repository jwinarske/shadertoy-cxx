# SPDX-License-Identifier: MIT
# Copyright (c) 2026 shadertoy-cxx contributors

cmake_minimum_required(VERSION 3.16)

project(shadertoy-cxx
    VERSION 0.3.0
    DESCRIPTION "Platform-agnostic Shadertoy renderer (OpenGL ES 3 + Vulkan)"
    LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "" FORCE)
endif()

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

# ── Back-end selection (independently gated) ──────────────────────────────────
# AUTO  = compile the back-end if its library is present (default)
# ON    = require it (configure error if missing)
# OFF   = exclude it
set(SHADERTOY_GL "AUTO" CACHE STRING "OpenGL ES 3.0 back-end: AUTO, ON, or OFF")
set(SHADERTOY_VULKAN "AUTO" CACHE STRING "Vulkan back-end: AUTO, ON, or OFF")
set(SHADERTOY_PIPEWIRE "AUTO"
    CACHE STRING "PipeWire mic-capture audio back-end: AUTO, ON, or OFF")
set(SHADERTOY_ALSA "AUTO"
    CACHE STRING "ALSA mic-capture audio back-end: AUTO, ON, or OFF")
set_property(CACHE SHADERTOY_GL PROPERTY STRINGS AUTO ON OFF)
set_property(CACHE SHADERTOY_VULKAN PROPERTY STRINGS AUTO ON OFF)
set_property(CACHE SHADERTOY_PIPEWIRE PROPERTY STRINGS AUTO ON OFF)
set_property(CACHE SHADERTOY_ALSA PROPERTY STRINGS AUTO ON OFF)
option(SHADERTOY_BUILD_EXAMPLES "Build the standalone offscreen example" OFF)

find_package(PkgConfig QUIET)

# OpenGL ES 3.0 (libglesv2 via pkg-config).
set(HAVE_GL 0)
if(NOT SHADERTOY_GL STREQUAL "OFF")
  if(PkgConfig_FOUND)
    pkg_check_modules(GLESV2 IMPORTED_TARGET glesv2)
  endif()
  if(GLESV2_FOUND)
    set(HAVE_GL 1)
  elseif(SHADERTOY_GL STREQUAL "ON")
    message(FATAL_ERROR "SHADERTOY_GL=ON but glesv2 (pkg-config) was not found")
  endif()
endif()

# Link glslang instead of shelling out to glslangValidator/glslc.
#
# Optional on purpose. Linking removes a runtime dependency from the target
# image, which matters because a missing compiler shows up only on the device,
# at the first shader, as a view that renders nothing. Shelling out is still
# worth keeping: it leaves the compiler swappable without rebuilding this
# library, and works on an image that ships the tool but not its development
# files. AUTO links when glslang is found; ON demands it; OFF keeps the
# subprocess path alone. The SHADERTOY_GLSLANG env override selects the
# subprocess path at runtime regardless.
set(SHADERTOY_GLSLANG_LINK "AUTO" CACHE STRING
    "Link glslang for GLSL->SPIR-V: AUTO, ON, or OFF")
set_property(CACHE SHADERTOY_GLSLANG_LINK PROPERTY STRINGS AUTO ON OFF)

# Vulkan.
set(HAVE_VULKAN 0)
if(NOT SHADERTOY_VULKAN STREQUAL "OFF")
  find_package(Vulkan QUIET)
  if(Vulkan_FOUND)
    set(HAVE_VULKAN 1)
  elseif(SHADERTOY_VULKAN STREQUAL "ON")
    message(FATAL_ERROR "SHADERTOY_VULKAN=ON but Vulkan was not found")
  endif()
endif()

# glslang, for the linked compiler. Only meaningful on a Vulkan build: the GL
# renderer hands GLSL to the driver and never needs SPIR-V.
set(HAVE_GLSLANG_LIB 0)
if(HAVE_VULKAN AND NOT SHADERTOY_GLSLANG_LINK STREQUAL "OFF")
  find_package(glslang CONFIG QUIET)
  # glslang's SPIR-V writer calls into SPIRV-Tools for disassembly and the
  # optimizer, and its package config does not always carry that through -- a
  # link then fails on spvContextCreate or spvValidatorOptions*. Whether it
  # resolves depends on the consumer's link line, so it happened to work for a
  # downstream shared library here while this project's own examples failed to
  # link. Name it, rather than depend on which link line is being built.
  find_library(SHADERTOY_SPIRV_TOOLS_OPT NAMES SPIRV-Tools-opt)
  find_library(SHADERTOY_SPIRV_TOOLS NAMES SPIRV-Tools)
  set(_glslang_ok FALSE)
  if(glslang_FOUND AND TARGET glslang::glslang AND
     TARGET glslang::glslang-default-resource-limits AND
     SHADERTOY_SPIRV_TOOLS_OPT AND SHADERTOY_SPIRV_TOOLS)
    set(_glslang_ok TRUE)
  endif()
  if(_glslang_ok)
    set(HAVE_GLSLANG_LIB 1)
    message(STATUS "shadertoy-cxx: linking glslang for GLSL->SPIR-V")
  elseif(glslang_FOUND AND NOT (SHADERTOY_SPIRV_TOOLS_OPT AND
                                SHADERTOY_SPIRV_TOOLS))
    # Finding one without the other is not a partial success: glslang does not
    # link without SPIRV-Tools.
    if(SHADERTOY_GLSLANG_LINK STREQUAL "ON")
      message(FATAL_ERROR
              "SHADERTOY_GLSLANG_LINK=ON but SPIRV-Tools was not found, and "
              "glslang cannot link without it. Install the SPIRV-Tools "
              "development package, or pass OFF to use the "
              "glslangValidator/glslc subprocess path instead.")
    endif()
    message(STATUS
            "shadertoy-cxx: glslang found but SPIRV-Tools was not; falling "
            "back to the glslangValidator/glslc subprocess path")
  elseif(SHADERTOY_GLSLANG_LINK STREQUAL "ON")
    message(FATAL_ERROR
            "SHADERTOY_GLSLANG_LINK=ON but glslang (with "
            "glslang-default-resource-limits) was not found. Install the "
            "glslang development package, or pass OFF to use the "
            "glslangValidator/glslc subprocess path instead.")
  else()
    message(STATUS
            "shadertoy-cxx: glslang not found; GLSL->SPIR-V will shell out to "
            "glslangValidator/glslc, which must then exist on the target")
  endif()
endif()

# PipeWire mic capture (libpipewire-0.3 via pkg-config) — optional, gated.
set(HAVE_PIPEWIRE 0)
if(NOT SHADERTOY_PIPEWIRE STREQUAL "OFF")
  if(PkgConfig_FOUND)
    pkg_check_modules(PIPEWIRE IMPORTED_TARGET libpipewire-0.3)
  endif()
  if(PIPEWIRE_FOUND)
    set(HAVE_PIPEWIRE 1)
  elseif(SHADERTOY_PIPEWIRE STREQUAL "ON")
    message(FATAL_ERROR
      "SHADERTOY_PIPEWIRE=ON but libpipewire-0.3 (pkg-config) was not found")
  endif()
endif()

# ALSA mic capture (libasound via pkg-config) — optional, gated.
set(HAVE_ALSA 0)
if(NOT SHADERTOY_ALSA STREQUAL "OFF")
  if(PkgConfig_FOUND)
    pkg_check_modules(ALSA IMPORTED_TARGET alsa)
  endif()
  if(ALSA_FOUND)
    set(HAVE_ALSA 1)
  elseif(SHADERTOY_ALSA STREQUAL "ON")
    message(FATAL_ERROR "SHADERTOY_ALSA=ON but alsa (pkg-config) was not found")
  endif()
endif()

# ── Generated config header ───────────────────────────────────────────────────
set(SHADERTOY_VERSION_MAJOR ${PROJECT_VERSION_MAJOR})
set(SHADERTOY_VERSION_MINOR ${PROJECT_VERSION_MINOR})
set(SHADERTOY_VERSION_PATCH ${PROJECT_VERSION_PATCH})
set(SHADERTOY_VERSION_STRING ${PROJECT_VERSION})
set(SHADERTOY_HAVE_GL ${HAVE_GL})
set(SHADERTOY_HAVE_VULKAN ${HAVE_VULKAN})
set(SHADERTOY_HAVE_PIPEWIRE ${HAVE_PIPEWIRE})
set(SHADERTOY_HAVE_ALSA ${HAVE_ALSA})
set(SHADERTOY_HAVE_JSON 1)  # loader uses the vendored nlohmann/json
set(SHADERTOY_SHADER_DIR ${CMAKE_INSTALL_FULL_DATADIR}/shadertoy-cxx/shaders)
configure_file(
  ${CMAKE_CURRENT_SOURCE_DIR}/include/shadertoy/config.hpp.in
  ${CMAKE_CURRENT_BINARY_DIR}/include/shadertoy/config.hpp
  @ONLY)

# ── Library ───────────────────────────────────────────────────────────────────
# Core (always): model, JSON loader (nlohmann/json), playlist, source wrappers.
set(SHADERTOY_SOURCES
    src/inputs.cpp
    src/program.cpp
    src/loader.cpp
    src/playlist.cpp
    src/audio.cpp)
set(SHADERTOY_PUBLIC_HEADERS
    include/shadertoy/inputs.hpp
    include/shadertoy/program.hpp
    include/shadertoy/loader.hpp
    include/shadertoy/playlist.hpp
    include/shadertoy/audio.hpp
    ${CMAKE_CURRENT_BINARY_DIR}/include/shadertoy/config.hpp)

if(HAVE_GL)
  list(APPEND SHADERTOY_SOURCES src/gl_renderer.cpp)
  list(APPEND SHADERTOY_PUBLIC_HEADERS include/shadertoy/gl_renderer.hpp)
endif()
# stb_image is the single translation unit instantiating the library, and both
# renderers decode texture channels through it -- so it is gated on either
# back-end rather than on GL, and listed once so it is never compiled twice.
if(HAVE_GL OR HAVE_VULKAN)
  list(APPEND SHADERTOY_SOURCES src/stb_image_impl.cpp)
endif()
if(HAVE_VULKAN)
  list(APPEND SHADERTOY_SOURCES src/spirv_compile.cpp src/vk_renderer.cpp
       src/vk_offscreen_renderer.cpp)
  if(HAVE_GLSLANG_LIB)
    list(APPEND SHADERTOY_SOURCES src/spirv_compile_glslang.cpp)
  endif()
  list(APPEND SHADERTOY_PUBLIC_HEADERS
       include/shadertoy/spirv_compile.hpp
       include/shadertoy/vk_renderer.hpp
       include/shadertoy/vk_offscreen_renderer.hpp)
endif()
if(HAVE_PIPEWIRE)
  # The PipeWire capture back-end; audio.cpp (core) provides the DSP + selector.
  list(APPEND SHADERTOY_SOURCES src/audio_pipewire.cpp)
  list(APPEND SHADERTOY_PUBLIC_HEADERS include/shadertoy/audio_pipewire.hpp)
endif()
if(HAVE_ALSA)
  # The ALSA capture back-end (works headless without a PipeWire daemon).
  list(APPEND SHADERTOY_SOURCES src/audio_alsa.cpp)
endif()

# No explicit SHARED: honor BUILD_SHARED_LIBS so the library can be built either
# way (default static). POSITION_INDEPENDENT_CODE keeps a static build linkable
# into a PIE executable.
add_library(shadertoy ${SHADERTOY_SOURCES})
add_library(shadertoy-cxx::shadertoy ALIAS shadertoy)

set_target_properties(shadertoy PROPERTIES
    VERSION   ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    POSITION_INDEPENDENT_CODE ON
    CXX_VISIBILITY_PRESET default)

target_include_directories(shadertoy PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

# Vendored header-only third-party deps (not exposed in public headers).
target_include_directories(shadertoy PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party/stb
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party)

if(HAVE_GL)
  target_link_libraries(shadertoy PUBLIC PkgConfig::GLESV2)
endif()
if(HAVE_VULKAN)
  target_link_libraries(shadertoy PUBLIC Vulkan::Vulkan)
endif()
# PRIVATE: glslang is an implementation detail of CompileToSpirv, and the
# define drives which translation unit supplies the backend stubs, so consumers
# neither link it nor need to agree on it.
if(HAVE_GLSLANG_LIB)
  target_link_libraries(shadertoy PRIVATE
                        glslang::glslang
                        glslang::glslang-default-resource-limits
                        ${SHADERTOY_SPIRV_TOOLS_OPT}
                        ${SHADERTOY_SPIRV_TOOLS})
  target_compile_definitions(shadertoy PRIVATE SHADERTOY_HAVE_GLSLANG_LIB=1)
else()
  target_compile_definitions(shadertoy PRIVATE SHADERTOY_HAVE_GLSLANG_LIB=0)
endif()
if(HAVE_PIPEWIRE)
  # PRIVATE: PipeWire is an implementation detail, absent from public headers.
  target_link_libraries(shadertoy PRIVATE PkgConfig::PIPEWIRE)
endif()
if(HAVE_ALSA)
  target_link_libraries(shadertoy PRIVATE PkgConfig::ALSA)
endif()

message(STATUS "shadertoy-cxx: OpenGL ES 3 back-end: ${HAVE_GL}")
message(STATUS "shadertoy-cxx: Vulkan back-end:      ${HAVE_VULKAN}")
message(STATUS "shadertoy-cxx: PipeWire mic capture: ${HAVE_PIPEWIRE}")
message(STATUS "shadertoy-cxx: ALSA mic capture:     ${HAVE_ALSA}")

# ── Install ───────────────────────────────────────────────────────────────────
install(TARGETS shadertoy
    EXPORT shadertoy-cxx-targets
    LIBRARY  DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE  DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME  DESTINATION ${CMAKE_INSTALL_BINDIR})

install(FILES ${SHADERTOY_PUBLIC_HEADERS}
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/shadertoy)

# Bundled shader set — only license-compatible shaders (see shaders/CREDITS.md).
install(FILES
    shaders/default.frag
    shaders/trail.json
    shaders/X3yXRd.json
    shaders/CREDITS.md
    DESTINATION ${CMAKE_INSTALL_DATADIR}/shadertoy-cxx/shaders)

# License texts. MIT needs its notice to travel with the binary, and so do the
# licenses of what is compiled into it: nlohmann/json always, stb_image with
# either back-end, and glslang plus SPIRV-Tools when they are linked, which on
# distributions that ship them only as static libraries means copied in.
set(SHADERTOY_LICENSE_FILES licenses/nlohmann-json.txt)
if(HAVE_GL OR HAVE_VULKAN)
  list(APPEND SHADERTOY_LICENSE_FILES licenses/stb.txt)
endif()
if(HAVE_GLSLANG_LIB)
  list(APPEND SHADERTOY_LICENSE_FILES licenses/glslang.txt licenses/SPIRV-Tools.txt)
endif()
install(FILES LICENSE
    DESTINATION ${CMAKE_INSTALL_DOCDIR})
install(FILES ${SHADERTOY_LICENSE_FILES}
    DESTINATION ${CMAKE_INSTALL_DOCDIR}/third_party)

# CMake package config.
set(SHADERTOY_INSTALL_CMAKEDIR ${CMAKE_INSTALL_LIBDIR}/cmake/shadertoy-cxx)
install(EXPORT shadertoy-cxx-targets
    FILE shadertoy-cxx-targets.cmake
    NAMESPACE shadertoy-cxx::
    DESTINATION ${SHADERTOY_INSTALL_CMAKEDIR})

configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/shadertoy-cxx-config.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/shadertoy-cxx-config.cmake
    INSTALL_DESTINATION ${SHADERTOY_INSTALL_CMAKEDIR})
write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/shadertoy-cxx-config-version.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion)
install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/shadertoy-cxx-config.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/shadertoy-cxx-config-version.cmake
    DESTINATION ${SHADERTOY_INSTALL_CMAKEDIR})

# pkg-config (so non-CMake consumers can also use a CMake-built install).
set(SHADERTOY_PC_REQUIRES "")
if(HAVE_GL)
  string(APPEND SHADERTOY_PC_REQUIRES "glesv2 ")
endif()
if(HAVE_VULKAN)
  string(APPEND SHADERTOY_PC_REQUIRES "vulkan ")
endif()
string(STRIP "${SHADERTOY_PC_REQUIRES}" SHADERTOY_PC_REQUIRES)

# PipeWire links privately (not in public headers): Requires.private only.
set(SHADERTOY_PC_REQUIRES_PRIVATE "")
if(HAVE_PIPEWIRE)
  string(APPEND SHADERTOY_PC_REQUIRES_PRIVATE "libpipewire-0.3 ")
endif()
if(HAVE_ALSA)
  string(APPEND SHADERTOY_PC_REQUIRES_PRIVATE "alsa ")
endif()
string(STRIP "${SHADERTOY_PC_REQUIRES_PRIVATE}" SHADERTOY_PC_REQUIRES_PRIVATE)
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/shadertoy-cxx.pc.in
    ${CMAKE_CURRENT_BINARY_DIR}/shadertoy-cxx.pc
    @ONLY)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/shadertoy-cxx.pc
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/pkgconfig)

if(SHADERTOY_BUILD_EXAMPLES)
  add_subdirectory(examples)
endif()
