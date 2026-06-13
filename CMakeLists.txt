cmake_minimum_required(VERSION 3.20)
project("vtf_viewer")

# Premake configurations → CMake build types
set(CMAKE_CONFIGURATION_TYPES "Debug;Release" CACHE STRING "" FORCE)
set(CMAKE_C_FLAGS_DEBUG "${CMAKE_C_FLAGS_DEBUG} /Zi /Od")
set(CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} /Zi /Od")
set(CMAKE_C_FLAGS_RELEASE   "-O3 -DNDEBUG")
set(CMAKE_CXX_FLAGS_RELEASE "-O3 -DNDEBUG")

#----------------------------------------------------------------------
# Project: vtf_viewer
#----------------------------------------------------------------------

file(GLOB vtf_viewer_SOURCES
    "src/core/*.h"
    "src/core/*.cpp"
    "src/debug/*.h"
    "src/debug/*.cpp"
    "src/fonts/*.h"
    "src/fonts/*.cpp"
    "src/win32/*.h"
    "src/win32/*.cpp"
    "src/win32/*.rc"
    "src/win32/*.ico"
)

add_executable(vtf_viewer ${vtf_viewer_SOURCES})

set_target_properties(vtf_viewer PROPERTIES
    CXX_STANDARD 17
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

if(CMAKE_BUILD_TYPE MATCHES Release)
    set_target_properties(vtf_viewer PROPERTIES WIN32_EXECUTABLE ON)
endif()

add_subdirectory("thirdparties/glfw")
add_subdirectory("thirdparties/imgui")
add_subdirectory("thirdparties/vtflib")

target_include_directories(vtf_viewer PRIVATE
    "src"
    "thirdparties/glfw/include"
    "thirdparties/imgui/include"
    "thirdparties/vtflib/include"
)

target_compile_definitions(vtf_viewer PRIVATE
    NOMINMAX
    VTFV_WINDOWS
    $<$<CONFIG:Debug>:VTFV_DEBUG>
    $<$<CONFIG:Release>:VTFV_RELEASE>
)

target_link_libraries(vtf_viewer PRIVATE
    glfw
    imgui
    vtflib
    "opengl32"
)
