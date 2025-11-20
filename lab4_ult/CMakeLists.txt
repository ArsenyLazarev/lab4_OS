cmake_minimum_required(VERSION 4.0)
project(MessageQueueSystem)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(MSVC)
    set(CMAKE_WIN32_EXECUTABLE 1)
endif()

# Общие настройки для обоих проектов
set(COMMON_SOURCES header.h)

# Receiver executable
add_executable(receiver receiver.cpp ${COMMON_SOURCES})
target_include_directories(receiver PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})

# Sender executable  
add_executable(sender sender.cpp ${COMMON_SOURCES})
target_include_directories(sender PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})

# Настройки для Windows
if(WIN32)
    target_link_libraries(receiver kernel32 user32)
    target_link_libraries(sender kernel32 user32)
endif()