cmake_minimum_required(VERSION 3.22)
project(algoanim)

find_package(OpenGL REQUIRED)
find_package(Freetype REQUIRED)

add_executable(algoanim
    src/main.c
    src/algorithms.c
    src/algorithms.h
    src/utils.c
    src/utils.h
)

target_include_directories(algoanim PRIVATE ${FREETYPE_INCLUDE_DIRS})

target_link_libraries(algoanim
    ${OPENGL_LIBRARIES}
    ${FREETYPE_LIBRARIES}
    "-framework GLUT"
)

file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/fonts DESTINATION ${CMAKE_BINARY_DIR})
