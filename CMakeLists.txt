# This module is included by the Bok root build.
set(sources
    hse/elaborator.cpp
    hse/encoder.cpp
    hse/graph.cpp
    hse/simulator.cpp
    hse/state.cpp
    hse/synthesize.cpp
)
add_library(bok_hse STATIC ${sources})
target_include_directories(bok_hse PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_hse PUBLIC bok_petri bok_boolean bok_prs bok_interpret_boolean bok_parse_cog bok_parse_expression bok_parse_bok bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources
        tests/helpers.cpp
        tests/simulator_tests.cpp
    )
    if(test_sources)
        add_executable(bok_hse_test ${test_sources})
        target_include_directories(bok_hse_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_hse_test PRIVATE bok_hse bok_petri bok_prs bok_interpret_hse bok_interpret_boolean bok_boolean bok_parse_chp bok_parse_astg bok_parse_dot bok_parse_cog bok_parse_expression bok_parse_bok bok_parse bok_common GTest::gtest_main)
        add_test(NAME hse COMMAND bok_hse_test)
    endif()
endif()
