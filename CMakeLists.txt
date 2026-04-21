cmake_minimum_required(VERSION 3.16)
project(FighterGame LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Use vcpkg toolchain if available
if(DEFINED ENV{VCPKG_ROOT})
    set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake" CACHE STRING "")
endif()

find_package(SFML 2.5 COMPONENTS graphics window system REQUIRED)
find_package(ENet CONFIG QUIET)

if (NOT ENet_FOUND)
    find_path(ENET_INCLUDE_DIR enet/enet.h)
    find_library(ENET_LIBRARY enet)
    if (ENET_INCLUDE_DIR AND ENET_LIBRARY)
        set(ENet_FOUND TRUE)
        set(ENet_INCLUDE_DIRS ${ENET_INCLUDE_DIR})
        set(ENet_LIBRARIES ${ENET_LIBRARY})
    endif()
endif()

if (NOT ENet_FOUND)
    message(FATAL_ERROR "Could not find ENet. Install with: vcpkg install enet")
endif()

# Client executable
add_executable(client src/game/client.cpp)
target_include_directories(client PRIVATE ${ENet_INCLUDE_DIRS} src)
target_link_libraries(client PRIVATE sfml-graphics sfml-window sfml-system ${ENet_LIBRARIES})

# Server executable
add_executable(server src/server/main_server.cpp)
target_include_directories(server PRIVATE ${ENet_INCLUDE_DIRS} src)
target_link_libraries(server PRIVATE ${ENet_LIBRARIES})

if (WIN32)
    target_link_libraries(client PRIVATE ws2_32)
    target_link_libraries(server PRIVATE ws2_32)
endif()