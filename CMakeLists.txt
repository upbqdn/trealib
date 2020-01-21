cmake_minimum_required(VERSION 3.9)
project(treap)

set(CMAKE_CXX_STANDARD 11)

set (CMAKE_CXX_FLAGS "-Wall -Wextra -ansi -pedantic -O2")

include_directories(include lib)

add_executable(treap tests/main.cpp lib/Treap.tpp include/Treap.hpp lib/Node.tpp lib/Node.hpp tests/main.hpp lib/Iterator.tpp lib/Iterator.hpp)
