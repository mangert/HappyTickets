# CMakeList.txt : CMake project for HappyTickets, include source and define
# project specific logic here.
#
cmake_minimum_required (VERSION 3.8)

# Enable Hot Reload for MSVC compilers if supported.
if (POLICY CMP0141)
  cmake_policy(SET CMP0141 NEW)
  set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT "$<IF:$<AND:$<C_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:MSVC>>,$<$<CONFIG:Debug,RelWithDebInfo>:EditAndContinue>,$<$<CONFIG:Debug,RelWithDebInfo>:ProgramDatabase>>")
endif()

project ("HappyTickets")

# Add source to this project's executable.
add_executable (HappyTickets "src/main.cpp")

# Опция для указания пути к тестам
set(TEST_DIR "${CMAKE_SOURCE_DIR}/1.Tickets" CACHE PATH "Path to test files")

# Копируем тесты в build directory
file(COPY ${TEST_DIR} DESTINATION ${CMAKE_BINARY_DIR})

# Передаем путь к тестам в код - исправлено имя цели на HappyTickets
target_compile_definitions(HappyTickets PRIVATE 
    TEST_DIR="${CMAKE_BINARY_DIR}/1.Tickets")

if (CMAKE_VERSION VERSION_GREATER 3.12)
  set_property(TARGET HappyTickets PROPERTY CXX_STANDARD 20)
endif()