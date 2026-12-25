cmake_minimum_required(VERSION 4.1.2)
project(rol-font-renderer C)

add_library(rol-font-renderer
  src/loaders/bdf.c
  src/font_loader.c
  src/errors.c
  src/display/string.c
  src/display/texture.c
  src/display/opengl/opengl.c
)

set_target_properties(rol-font-renderer PROPERTIES
  OUTPUT_NAME rol-font-renderer
  EXPORT_NAME lib
)

find_package(OpenGL REQUIRED)
target_link_libraries(rol-font-renderer OpenGL::GL)
find_package(GLEW)
target_link_libraries(rol-font-renderer GLEW::GLEW)

target_include_directories(rol-font-renderer PUBLIC
  $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
add_subdirectory(examples)

include(GNUInstallDirs)

install(
  TARGETS rol-font-renderer
  EXPORT rol-font-renderer-targets
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

install(
  DIRECTORY "${PROJECT_SOURCE_DIR}/include/"
  DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
  FILES_MATCHING PATTERN "*.h"
)

install(
  EXPORT rol-font-renderer-targets
  FILE rol-font-renderer-targets.cmake
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/rol-font-renderer
  NAMESPACE rol-font-renderer::
)

include(CMakePackageConfigHelpers)

configure_package_config_file(
  "cmake/rol-font-renderer-config.cmake.in"
  "rol-font-renderer-config.cmake"
  INSTALL_DESTINATION
  "${CMAKE_INSTALL_LIBDIR}/cmake/rol-font-renderer"
)

install(
  FILES "${CMAKE_CURRENT_BINARY_DIR}/rol-font-renderer-config.cmake"
  DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/rol-font-renderer"
)
