cmake_minimum_required(VERSION 3.10)

project(CameraSimulator)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED True)

include_directories(include)

aux_source_directory(./src SRC_LIST)
add_executable(CameraSimulator ${SRC_LIST})