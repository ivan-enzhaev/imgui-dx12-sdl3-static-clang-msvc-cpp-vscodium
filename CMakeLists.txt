cmake_minimum_required(VERSION 3.29)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

project(imgui-dx12-sdl3-static-clang-msvc-cpp-vscodium LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded")

# =============================================================================
# Paths (All library versions visible in one place)
# =============================================================================
set(LIBS_ROOT  "C:/libs")
set(SDL3_PATH  "${LIBS_ROOT}/sdl3-3.4.22-clang-msvc" CACHE PATH "Path to static SDL3 installation")
set(IMGUI_PATH "${LIBS_ROOT}/imgui-1.93.1"           CACHE PATH "Path to Dear ImGui")

list(APPEND CMAKE_PREFIX_PATH "${SDL3_PATH}")

# =============================================================================
# Packages
# =============================================================================
find_package(SDL3 REQUIRED CONFIG)

# =============================================================================
# Target
# =============================================================================
set(APP_TARGET app)

set(PROJECT_SOURCES
    src/main.cpp
)

add_executable(${APP_TARGET} ${PROJECT_SOURCES})

set_target_properties(${APP_TARGET} PROPERTIES
    LINKER_TYPE LLD
)

if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
    set_target_properties(${APP_TARGET} PROPERTIES
        WIN32_EXECUTABLE TRUE
    )
endif()

# =============================================================================
# Libraries
# =============================================================================

# --- Dear ImGui (SDL3 + DirectX 12 backends) ---------------------------------
add_library(imgui STATIC
    "${IMGUI_PATH}/imgui.cpp"
    "${IMGUI_PATH}/imgui_demo.cpp"
    "${IMGUI_PATH}/imgui_draw.cpp"
    "${IMGUI_PATH}/imgui_tables.cpp"
    "${IMGUI_PATH}/imgui_widgets.cpp"
    "${IMGUI_PATH}/backends/imgui_impl_sdl3.cpp"
    "${IMGUI_PATH}/backends/imgui_impl_dx12.cpp"
)
target_include_directories(imgui SYSTEM PUBLIC
    "${IMGUI_PATH}"
    "${IMGUI_PATH}/backends"
)
target_link_libraries(imgui PUBLIC
    SDL3::SDL3-static
    d3d12
    dxgi
    d3dcompiler
)

# =============================================================================
# Link Libraries
# =============================================================================
target_link_libraries(${APP_TARGET} PRIVATE
    imgui
    SDL3::SDL3-static
    d3d12
    dxgi
    dxguid
    d3dcompiler
)
