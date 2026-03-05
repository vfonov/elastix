#cmake_minimum_required( VERSION 2.8 )
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)


include( CTest )
enable_testing()

add_subdirectory( src )
