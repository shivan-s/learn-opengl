cmake_minimum_required(VERSION 4.2.1)
project(LearnOpenGL)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(external/glfw)

add_executable(${PROJECT_NAME} src/main.cpp)

target_include_directories(${PROJECT_NAME}
	PUBLIC
	external/glfw/include
)
target_link_libraries(${PROJECT_NAME}
	PUBLIC
	glfw)
