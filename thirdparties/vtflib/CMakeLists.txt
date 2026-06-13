cmake_minimum_required(VERSION 3.20)
project("")

#----------------------------------------------------------------------
# Project: vtflib
#----------------------------------------------------------------------

file(GLOB vtflib_SOURCES
    "src/*.h"
    "src/*.cpp"
)

add_library(vtflib STATIC ${vtflib_SOURCES})

set_target_properties(vtflib PROPERTIES
    CXX_STANDARD 17
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_include_directories(vtflib PRIVATE
    "include/vtflib"
)

target_compile_options(vtflib PRIVATE
    -fpermissive
    -D_CRT_SECURE_NO_WARNINGS
)

set_target_properties(vtflib PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "/lib"
    ARCHIVE_OUTPUT_DIRECTORY "/lib"
    LIBRARY_OUTPUT_DIRECTORY "/lib"
)
