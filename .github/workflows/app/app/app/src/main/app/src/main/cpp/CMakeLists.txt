cmake_minimum_required(VERSION 3.22.1)
project("uneral")

add_library(
    uneral
    SHARED
    native-lib.cpp
    renderer.cpp
)

find_library(log-lib log)
find_library(gles3-lib GLESv3)
find_library(egl-lib EGL)

target_link_libraries(
    uneral
    ${log-lib}
    ${gles3-lib}
    ${egl-lib}
)
