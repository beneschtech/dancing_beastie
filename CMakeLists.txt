cmake_minimum_required(VERSION 3.16)
project(dancebeastie LANGUAGES C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)

# pkg-config works the same on FreeBSD (pkg install sdl2 sdl2_image mesa-libs pkgconf)
# and Linux (libsdl2-dev libsdl2-image-dev libgles-dev), and picks up Mesa's
# glesv2.pc so we link the real GLESv2 rather than desktop libGL.
find_package(PkgConfig REQUIRED)
pkg_check_modules(SDL2       REQUIRED IMPORTED_TARGET sdl2)
pkg_check_modules(SDL2_IMAGE REQUIRED IMPORTED_TARGET SDL2_image)
pkg_check_modules(GLESV2     REQUIRED IMPORTED_TARGET glesv2)

# Embed dancebeastie.png as the default sprite (regenerated when the PNG changes).
set(SPRITE_PNG ${CMAKE_CURRENT_SOURCE_DIR}/dancebeastie.png)
set(SPRITE_H   ${CMAKE_CURRENT_BINARY_DIR}/sprite_png.h)
add_custom_command(
    OUTPUT  ${SPRITE_H}
    COMMAND ${CMAKE_COMMAND} -DINPUT=${SPRITE_PNG} -DOUTPUT=${SPRITE_H}
            -DSYMBOL=sprite_png -P ${CMAKE_CURRENT_SOURCE_DIR}/cmake/embed_file.cmake
    DEPENDS ${SPRITE_PNG} ${CMAKE_CURRENT_SOURCE_DIR}/cmake/embed_file.cmake
    COMMENT "Embedding dancebeastie.png"
    VERBATIM
)

add_executable(dancebeastie dancebeastie.c ${SPRITE_H})
target_include_directories(dancebeastie PRIVATE ${CMAKE_CURRENT_BINARY_DIR})

# sdl2.pc adds .../include/SDL2 to the include path, matching `#include <SDL.h>`.
target_link_libraries(dancebeastie PRIVATE
    PkgConfig::SDL2
    PkgConfig::SDL2_IMAGE
    PkgConfig::GLESV2
    m
)

if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(dancebeastie PRIVATE -Wall -Wextra)
endif()

install(TARGETS dancebeastie RUNTIME DESTINATION bin)
