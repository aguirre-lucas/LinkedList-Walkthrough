cmake_minimum_required(VERSION 3.28)
project(LinkedListDemo)
set(CMAKE_CXX_STANDARD 14)

include_directories(.)

add_executable(main
        main.cpp
        LinkedList.cpp
        LinkedList.hpp
        main.cpp
)