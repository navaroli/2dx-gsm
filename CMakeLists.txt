cmake_minimum_required(VERSION 3.16)

project(2dx-gsm VERSION 1.3.0.0 LANGUAGES CXX)

add_library(${PROJECT_NAME} SHARED ${SOURCE_FILES})

target_sources(${PROJECT_NAME} PRIVATE
    src/api.cc
    src/bm2dx.cc
    src/bm2dx_offsets.cc
    src/hooks.cc
    src/config.cc
    src/dllmain.cc
)

target_compile_features(${PROJECT_NAME} PRIVATE cxx_std_23)
target_compile_definitions(${PROJECT_NAME} PRIVATE -DUNICODE -D_UNICODE -DWIN32_LEAN_AND_MEAN)

find_package(safetyhook CONFIG REQUIRED)
find_package(spdlog CONFIG REQUIRED)

target_link_libraries(${PROJECT_NAME}
    spdlog::spdlog
    safetyhook::safetyhook
)

target_include_directories(${PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_BINARY_DIR}/macros
)

target_precompile_headers(${PROJECT_NAME} PRIVATE
    <spdlog/spdlog.h>
)

if (MINGW)
    set_target_properties(${PROJECT_NAME} PROPERTIES PREFIX "")
    target_compile_options(${PROJECT_NAME} PRIVATE -fvisibility=hidden)
endif()

file(GLOB VERSIONS cmake/2dx-gsm.*.cmake)

foreach(VERSION_PATH ${VERSIONS})
    get_filename_component(VERSION_FILE ${VERSION_PATH} NAME)
    message(STATUS "Adding game support from ${VERSION_FILE}...")

    unset(EXPECTED_BM2DX_PRODUCT_TYPE)
    unset(RESOLVED_GAUGE_DATA_PTR)
    unset(RESOLVED_GAUGE_DATA_GHOST_OFFSET)
    unset(RESOLVED_GAUGE_DATA_COUNT_OFFSET)
    unset(RESOLVED_GAUGE_DATA_PLAYER_OFFSET)
    unset(RESOLVED_FLAT_GRAPH_COUNT_PTR)
    unset(RESOLVED_FLAT_P1_GRAPH_PTR)
    unset(RESOLVED_FLAT_P2_GRAPH_PTR)
    unset(RESOLVED_IS_DAN_PRACTICE_FN)
    unset(RESOLVED_P1_RESULT_GRAPH_PTR)
    unset(RESOLVED_P2_RESULT_GRAPH_PTR)
    unset(RESOLVED_TARGET_QUICK_RETRY)
    unset(RESOLVED_WIDE_GAUGE_VALUES)
    unset(RESOLVED_HAS_RESULT_GRAPH_STATE)
    unset(RESOLVED_GAUGE_RENDER_PLAYER_SOURCE)
    unset(RESOLVED_GAUGE_RENDER_PLAYER_STACK_OFFSET)
    unset(RESOLVED_GAME_TYPE_STEP_UP)
    unset(RESOLVED_GAME_TYPE_PREMIUM_FREE)

    include(${VERSION_PATH})

    if(DEFINED RESOLVED_GAUGE_DATA_PTR)
        set(HAS_RESOLVED_GAUGE_DATA_PTR 1)
    else()
        set(HAS_RESOLVED_GAUGE_DATA_PTR 0)
    endif()

    if(DEFINED RESOLVED_FLAT_GRAPH_COUNT_PTR)
        set(HAS_RESOLVED_FLAT_GRAPH_DATA 1)
    else()
        set(HAS_RESOLVED_FLAT_GRAPH_DATA 0)
    endif()

    if(DEFINED RESOLVED_IS_DAN_PRACTICE_FN)
        set(HAS_RESOLVED_IS_DAN_PRACTICE_FN 1)
    else()
        set(HAS_RESOLVED_IS_DAN_PRACTICE_FN 0)
    endif()

    if(DEFINED RESOLVED_P1_RESULT_GRAPH_PTR)
        set(HAS_RESOLVED_RESULT_GRAPH_PTR 1)
    else()
        set(HAS_RESOLVED_RESULT_GRAPH_PTR 0)
    endif()

    if(DEFINED RESOLVED_TARGET_QUICK_RETRY)
        set(HAS_RESOLVED_TARGET_QUICK_RETRY 1)
    else()
        set(HAS_RESOLVED_TARGET_QUICK_RETRY 0)
    endif()

    if(DEFINED RESOLVED_WIDE_GAUGE_VALUES)
        set(HAS_RESOLVED_WIDE_GAUGE_VALUES 1)
    else()
        set(HAS_RESOLVED_WIDE_GAUGE_VALUES 0)
    endif()

    if(DEFINED RESOLVED_HAS_RESULT_GRAPH_STATE)
        set(HAS_RESOLVED_HAS_RESULT_GRAPH_STATE 1)
    else()
        set(HAS_RESOLVED_HAS_RESULT_GRAPH_STATE 0)
    endif()

    if(DEFINED RESOLVED_GAUGE_RENDER_PLAYER_SOURCE)
        set(HAS_RESOLVED_GAUGE_RENDER_PLAYER_SOURCE 1)
    else()
        set(HAS_RESOLVED_GAUGE_RENDER_PLAYER_SOURCE 0)
    endif()

    if(DEFINED RESOLVED_GAUGE_RENDER_PLAYER_STACK_OFFSET)
        set(HAS_RESOLVED_GAUGE_RENDER_PLAYER_STACK_OFFSET 1)
    else()
        set(HAS_RESOLVED_GAUGE_RENDER_PLAYER_STACK_OFFSET 0)
    endif()

    if(DEFINED RESOLVED_GAME_TYPE_STEP_UP)
        set(HAS_RESOLVED_GAME_TYPE_STEP_UP 1)
    else()
        set(HAS_RESOLVED_GAME_TYPE_STEP_UP 0)
    endif()

    if(DEFINED RESOLVED_GAME_TYPE_PREMIUM_FREE)
        set(HAS_RESOLVED_GAME_TYPE_PREMIUM_FREE 1)
    else()
        set(HAS_RESOLVED_GAME_TYPE_PREMIUM_FREE 0)
    endif()

    set(VERSION_FILENAME "macros/version.${EXPECTED_BM2DX_PRODUCT_VERSION}.cc")
    string(REPLACE "-" "_" EXPECTED_BM2DX_PRODUCT_VERSION ${EXPECTED_BM2DX_PRODUCT_VERSION})
    configure_file(src/version.cc.in ${VERSION_FILENAME} @ONLY)
    target_sources(${PROJECT_NAME} PRIVATE ${CMAKE_CURRENT_BINARY_DIR}/${VERSION_FILENAME})
endforeach()

configure_file(src/version.h.in macros/version.h @ONLY)