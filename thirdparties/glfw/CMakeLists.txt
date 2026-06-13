cmake_minimum_required(VERSION 3.20)
project("")

#----------------------------------------------------------------------
# Project: glfw
#----------------------------------------------------------------------

set(glfw_SOURCES
    "include/glfw/glfw3.h"
    "include/glfw/glfw3native.h"
    "src/internal.h"
    "src/platform.h"
    "src/mappings.h"
    "src/context.c"
    "src/init.c"
    "src/input.c"
    "src/monitor.c"
    "src/platform.c"
    "src/vulkan.c"
    "src/window.c"
    "src/egl_context.c"
    "src/osmesa_context.c"
    "src/null_platform.h"
    "src/null_joystick.h"
    "src/null_init.c"
    "src/null_monitor.c"
    "src/null_window.c"
    "src/null_joystick.c"
    "src/win32_time.h"
    "src/win32_thread.h"
    "src/win32_module.c"
    "src/win32_time.c"
    "src/win32_thread.c"
    "src/win32_platform.h"
    "src/win32_joystick.h"
    "src/win32_init.c"
    "src/win32_joystick.c"
    "src/win32_monitor.c"
    "src/win32_window.c"
    "src/wgl_context.c"
)

add_library(glfw STATIC ${glfw_SOURCES})

set_target_properties(glfw PROPERTIES
    CXX_STANDARD 17
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_include_directories(glfw PRIVATE
    "include"
)

target_compile_definitions(glfw PRIVATE
    _GLFW_WIN32
    _CRT_SECURE_NO_WARNINGS
)

target_link_libraries(glfw PRIVATE
    "opengl32.lib"
    "Dwmapi.lib"
)

set_target_properties(glfw PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "/lib"
    ARCHIVE_OUTPUT_DIRECTORY "/lib"
    LIBRARY_OUTPUT_DIRECTORY "/lib"
)
