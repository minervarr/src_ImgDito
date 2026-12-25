cmake_minimum_required(VERSION 3.22.1)
project(imgdito LANGUAGES C CXX)

# ---- Shared first-party libraries (T30): ONE checkout of each, next to the apps, never a per-app copy.
# Override any of them with -DVK_CANVAS_DIR=... -DFONT_ENGINE_DIR=... -DVKC_DIR=...
get_filename_component(MINERVARR_ROOT "${CMAKE_CURRENT_LIST_DIR}/.." ABSOLUTE)
set(VK_CANVAS_DIR   "${MINERVARR_ROOT}/src-vulkan-canvas-engine"   CACHE PATH "src-vulkan-canvas-engine checkout (sibling)")
set(FONT_ENGINE_DIR "${MINERVARR_ROOT}/src-vulkan-font-engine" CACHE PATH "src-vulkan-font-engine checkout (sibling)")
set(VKC_DIR         "${MINERVARR_ROOT}/src-vulkan-compute-engine"         CACHE PATH "src-vulkan-compute-engine checkout (sibling, optional)")
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# ---- Submodules (framework/archive_engine, third_party/libjpeg-turbo) must be checked out.
foreach(_imgdito_sub framework/archive_engine/core third_party/libjpeg-turbo)
  if(NOT EXISTS "${CMAKE_CURRENT_LIST_DIR}/${_imgdito_sub}/CMakeLists.txt")
    message(FATAL_ERROR
      "src-image-editor: falta el submodulo '${_imgdito_sub}' (carpeta vacia o ausente).\n"
      "Desde la raiz de src-image-editor ejecuta: git submodule update --init --recursive")
  endif()
endforeach()
unset(_imgdito_sub)

include(cmake/TurboJpeg.cmake)   # before img_decode_kit

add_subdirectory(${VK_CANVAS_DIR}/first_party/img_decode_kit/core
                 ${CMAKE_BINARY_DIR}/img_decode_kit)

set(FT_DISABLE_PNG       ON CACHE BOOL "" FORCE)
set(FT_DISABLE_HARFBUZZ  ON CACHE BOOL "" FORCE)
set(FT_DISABLE_BROTLI    ON CACHE BOOL "" FORCE)
set(FT_DISABLE_BZIP2     ON CACHE BOOL "" FORCE)
add_subdirectory(${FONT_ENGINE_DIR}/third_party/freetype
                 ${CMAKE_BINARY_DIR}/freetype)

find_package(ZLIB REQUIRED)

# archive_engine: arc_fs only (arc_archive would download libarchive).
set(ARC_BUILD_ARCHIVE OFF CACHE BOOL "" FORCE)
set(ARC_BUILD_NET     OFF CACHE BOOL "" FORCE)
set(ARC_BUILD_TAG     OFF CACHE BOOL "" FORCE)
set(ARC_BUILD_FS      ON  CACHE BOOL "" FORCE)
add_subdirectory(framework/archive_engine/core ${CMAKE_BINARY_DIR}/archive_engine)

add_subdirectory(core)

# UI-free GUI logic (picker model, ...); the vk_canvas screens build only for Android.
# Tests live in the sibling repository test-image-editor.
add_library(imgdito_gui_model STATIC gui/picker_model.cc gui/export_worker.cc)
target_include_directories(imgdito_gui_model PUBLIC gui)
target_link_libraries(imgdito_gui_model PUBLIC arc_fs imgdito_core)
