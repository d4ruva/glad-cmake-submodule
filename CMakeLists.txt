# vendor/glad/CMakeLists.txt

cmake_minimum_required(VERSION 3.10)

# Create a static library from glad.c
add_library(glad STATIC src/glad.c)

# Add include directory for glad headers
target_include_directories(glad PUBLIC include)
