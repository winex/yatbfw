cmake_minimum_required(VERSION 3.28)

project(dbusmenu-cmd VERSION 1.0.0 LANGUAGES CXX)

find_package(dbusmenu-qt6 REQUIRED)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 COMPONENTS Core Gui Widgets DBus)

add_executable(dbusmenu-cmd
    main.cpp
)

include_directories(${dbusmenu-qt6_INCLUDE_DIRS})
target_link_libraries(dbusmenu-cmd PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets Qt::DBus dbusmenu-qt6)

install(TARGETS dbusmenu-cmd DESTINATION bin)
