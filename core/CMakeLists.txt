add_library(imgdito_core STATIC
    image_io.cc image_io_stbw.cc watermark.cc compose.cc pdf_writer.cc export.cc)
target_include_directories(imgdito_core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party)
target_link_libraries(imgdito_core PUBLIC img_decode_kit turbojpeg-static freetype ZLIB::ZLIB)
