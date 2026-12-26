cmake_minimum_required(VERSION 3.22.1)
project(imgdito LANGUAGES C CXX)

# ---- Sibling checkout of the shared first-party library (not bundled): src_VkCanvasLbLaw (img_decode_kit).
# Override with -DVK_CANVAS_DIR=...
get_filename_component(MINERVARR_ROOT "${CMAKE_CURRENT_LIST_DIR}/.." ABSOLUTE)
set(VK_CANVAS_DIR "${MINERVARR_ROOT}/src_VkCanvasLbLaw" CACHE PATH "src_VkCanvasLbLaw checkout (sibling)")
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# ---- Bundled submodules (third_party/src_ArchiveEngine, libjpeg-turbo, freetype) must be checked out.
foreach(_imgdito_sub src_ArchiveEngine libjpeg-turbo freetype)
  if(NOT EXISTS "${CMAKE_CURRENT_LIST_DIR}/third_party/${_imgdito_sub}/CMakeLists.txt")
    message(FATAL_ERROR
      "src_ImageEditor: missing submodule 'third_party/${_imgdito_sub}' (empty or absent folder).\n"
      "From the root of src_ImageEditor run: git submodule update --init --recursive")
  endif()
endforeach()
unset(_imgdito_sub)

include(cmake/TurboJpeg.cmake)   # before img_decode_kit

# img_decode_kit: the library moves from first_party/img_decode_kit/core to first_party/img_decode_kit
# (VkCanvasLbLaw refactor); accept both layouts.
if(EXISTS "${VK_CANVAS_DIR}/first_party/img_decode_kit/core/CMakeLists.txt")
  set(_imgdito_idk "${VK_CANVAS_DIR}/first_party/img_decode_kit/core")
else()
  set(_imgdito_idk "${VK_CANVAS_DIR}/first_party/img_decode_kit")
endif()
add_subdirectory(${_imgdito_idk} ${CMAKE_BINARY_DIR}/img_decode_kit)

set(FT_DISABLE_PNG       ON CACHE BOOL "" FORCE)
set(FT_DISABLE_HARFBUZZ  ON CACHE BOOL "" FORCE)
set(FT_DISABLE_BROTLI    ON CACHE BOOL "" FORCE)
set(FT_DISABLE_BZIP2     ON CACHE BOOL "" FORCE)
add_subdirectory(third_party/freetype ${CMAKE_BINARY_DIR}/freetype)

find_package(ZLIB REQUIRED)

# src_ArchiveEngine: arc_fs only (arc_archive would download libarchive).
set(ARC_BUILD_ARCHIVE OFF CACHE BOOL "" FORCE)
set(ARC_BUILD_NET     OFF CACHE BOOL "" FORCE)
set(ARC_BUILD_TAG     OFF CACHE BOOL "" FORCE)
set(ARC_BUILD_FS      ON  CACHE BOOL "" FORCE)
add_subdirectory(third_party/src_ArchiveEngine ${CMAKE_BINARY_DIR}/archive_engine)

add_subdirectory(core)

# UI-free GUI logic (picker model, ...); the vk_canvas screens build only for Android.
# Tests live in the sibling repository test_ImageEditor.
add_library(imgdito_gui_model STATIC gui/picker_model.cc gui/export_worker.cc)
target_include_directories(imgdito_gui_model PUBLIC gui)
target_link_libraries(imgdito_gui_model PUBLIC arc_fs imgdito_core)
