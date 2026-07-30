file(GLOB SOURCES "common/*.c")

foreach (DAY RANGE 1 21)
  pad_string(PADDED_DAY ${DAY} 2)
  list(APPEND SOURCES "day${PADDED_DAY}.c")
endforeach ()

add_library(libaoc2015 ${SOURCES})

target_compile_options(aoc2015 PRIVATE -Wall -Wpedantic -Wextra -Wno-unused-function)
    
find_package(PkgConfig REQUIRED)
pkg_check_modules(LIBJQ REQUIRED IMPORTED_TARGET libjq)
target_link_libraries(libaoc2015 PRIVATE PkgConfig::LIBJQ)

target_include_directories(libaoc2015 PUBLIC ${CMAKE_SOURCE_DIR}/include)
