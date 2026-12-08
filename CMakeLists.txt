cmake_minimum_required(VERSION 3.16...3.30)
project(baseLab LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(Geant4 REQUIRED ui_all vis_all)

file(GLOB SOURCE_LAB_SOURCES CONFIGURE_DEPENDS ${PROJECT_SOURCE_DIR}/src/*.cc)
file(GLOB SOURCE_LAB_HEADERS ${PROJECT_SOURCE_DIR}/include/*.hh)

add_executable(baseLab baseLab.cc ${SOURCE_LAB_SOURCES} ${SOURCE_LAB_HEADERS})
target_include_directories(baseLab PRIVATE ${PROJECT_SOURCE_DIR}/include)
target_link_libraries(baseLab PRIVATE ${Geant4_LIBRARIES})
target_compile_definitions(baseLab PRIVATE BASELAB_SOURCE_DIR="${PROJECT_SOURCE_DIR}")

include(CTest)
if(BUILD_TESTING)
  add_executable(score_statistics_test tests/score_statistics.cc src/BaseLabScoreStatistics.cc)
  target_include_directories(score_statistics_test PRIVATE ${PROJECT_SOURCE_DIR}/include)
  target_link_libraries(score_statistics_test PRIVATE ${Geant4_LIBRARIES})
  add_test(NAME score_statistics COMMAND score_statistics_test)
  add_executable(random_state_test tests/random_state.cc)
  target_link_libraries(random_state_test PRIVATE ${Geant4_LIBRARIES})
  add_test(NAME random_state
    COMMAND ${CMAKE_COMMAND}
      "-DAPP=$<TARGET_FILE:baseLab>"
      "-DREADER=$<TARGET_FILE:random_state_test>"
      "-DTEST_DIR=${PROJECT_BINARY_DIR}/random-state-test"
      "-DMT_ENABLED=${Geant4_multithreaded_FOUND}"
      -P "${PROJECT_SOURCE_DIR}/tests/random_state.cmake")
endif()

set(BASELAB_REQUIRED_MACROS
  gui.mac
  init_vis.mac
  vis.mac
  run.mac
  run-simple.mac
  source-co60.mac
)

foreach(_macro ${BASELAB_REQUIRED_MACROS})
  if(NOT EXISTS "${PROJECT_SOURCE_DIR}/macros/${_macro}")
    message(FATAL_ERROR "Missing required macro: macros/${_macro}")
  endif()
  configure_file(
    ${PROJECT_SOURCE_DIR}/macros/${_macro}
    ${PROJECT_BINARY_DIR}/${_macro}
    COPYONLY
  )
endforeach()

install(TARGETS baseLab RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
