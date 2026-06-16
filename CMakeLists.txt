cmake_minimum_required(VERSION 3.16)

set(ARDUINO_BOARD "arduino-uno" CACHE STRING "Target board (see boards/)")
set(ARDUINO_PORT "" CACHE STRING "Serial port for upload/monitor (e.g. COM3, /dev/ttyACM0)")

project(arduino_app NONE)

find_program(ARDUINO_CLI arduino-cli)
if(NOT ARDUINO_CLI)
    message(FATAL_ERROR
        "arduino-cli not found in PATH.\n"
        "Install it from https://arduino.github.io/arduino-cli and re-run.")
endif()

set(_board_file "${CMAKE_CURRENT_SOURCE_DIR}/boards/${ARDUINO_BOARD}.cmake")
if(NOT EXISTS "${_board_file}")
    file(GLOB _boards RELATIVE "${CMAKE_CURRENT_SOURCE_DIR}/boards"
        "${CMAKE_CURRENT_SOURCE_DIR}/boards/*.cmake")
    list(TRANSFORM _boards REPLACE "\\.cmake$" "")
    string(REPLACE ";" "\n  " _boards "${_boards}")
    message(FATAL_ERROR "Unknown board '${ARDUINO_BOARD}'. Available boards:\n  ${_boards}")
endif()
include("${_board_file}")

set(_sketch   "${CMAKE_CURRENT_SOURCE_DIR}/src")
set(_data_dir "${CMAKE_CURRENT_SOURCE_DIR}/.arduino")
set(_config   "${CMAKE_BINARY_DIR}/arduino-cli.yaml")
set(_output   "${CMAKE_BINARY_DIR}/output")

if(ARDUINO_INDEX_URL)
    set(_urls_block "board_manager:\n  additional_urls:\n    - ${ARDUINO_INDEX_URL}\n")
else()
    set(_urls_block "")
endif()

file(WRITE "${_config}"
"directories:\n"
"  data: ${_data_dir}/data\n"
"  downloads: ${_data_dir}/staging\n"
"  user: ${_data_dir}/user\n"
"${_urls_block}")

set(_cli ${ARDUINO_CLI} --config-file "${_config}")

add_custom_target(deps
    COMMAND ${_cli} core update-index
    COMMAND ${_cli} core install ${ARDUINO_CORE}
    COMMENT "Installing Arduino core: ${ARDUINO_CORE}"
    USES_TERMINAL)

add_custom_target(${PROJECT_NAME} ALL
    COMMAND ${_cli} compile
            --fqbn ${ARDUINO_FQBN}
            --build-path "${_output}"
            "${_sketch}"
    DEPENDS deps
    COMMENT "Building sketch for ${ARDUINO_FQBN}"
    USES_TERMINAL)

add_custom_target(upload
    COMMAND ${_cli} upload
            --fqbn ${ARDUINO_FQBN}
            --port "${ARDUINO_PORT}"
            --input-dir "${_output}"
            "${_sketch}"
    DEPENDS ${PROJECT_NAME}
    COMMENT "Uploading to ${ARDUINO_PORT}"
    USES_TERMINAL)

add_custom_target(monitor
    COMMAND ${_cli} monitor --port "${ARDUINO_PORT}" --fqbn ${ARDUINO_FQBN}
    USES_TERMINAL)
