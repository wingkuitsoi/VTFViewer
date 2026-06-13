cmake_minimum_required(VERSION 3.20)
project("")

#----------------------------------------------------------------------
# Project: imgui
#----------------------------------------------------------------------

file(GLOB_RECURSE imgui_SOURCES
    "src/**.h"
    "src/**.cpp"
)

add_library(imgui STATIC ${imgui_SOURCES})

set_target_properties(imgui PROPERTIES
    CXX_STANDARD 17
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_include_directories(imgui PRIVATE
    "include/imgui"
    "../glfw/include"
)

target_compile_definitions(imgui PRIVATE
    _CRT_SECURE_NO_WARNINGS
)

target_link_libraries(imgui PRIVATE
    "opengl32.lib"
)

set_target_properties(imgui PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "/lib"
    ARCHIVE_OUTPUT_DIRECTORY "/lib"
    LIBRARY_OUTPUT_DIRECTORY "/lib"
)
