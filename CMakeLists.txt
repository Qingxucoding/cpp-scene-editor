cmake_minimum_required(VERSION 3.16)
project(CppSceneEditor LANGUAGES CXX)

if(NOT WIN32)
    message(FATAL_ERROR "The scene editor uses the Windows file picker and requires Windows.")
endif()

find_package(SDL2 CONFIG REQUIRED)

add_executable(scene-editor
    src/main.cpp
    src/TRDrawableMesh.cpp
    src/TRFrameBuffer.cpp
    src/TRRenderer.cpp
    src/TRShadingPipeline.cpp
    src/TRTexture2D.cpp
    src/TRUtils.cpp
    src/TRWindowsApp.cpp
)
set_target_properties(scene-editor PROPERTIES
    CXX_STANDARD 11
    CXX_STANDARD_REQUIRED YES
    CXX_EXTENSIONS NO
    VS_DEBUGGER_WORKING_DIRECTORY "$<TARGET_FILE_DIR:scene-editor>"
)
target_include_directories(scene-editor PRIVATE include)
target_link_libraries(scene-editor PRIVATE SDL2::SDL2main SDL2::SDL2 ole32 uuid)
if(MSVC)
    target_compile_options(scene-editor PRIVATE /utf-8)
endif()

add_custom_command(TARGET scene-editor POST_BUILD
    COMMAND "${CMAKE_COMMAND}" -E copy_directory
        "${CMAKE_CURRENT_SOURCE_DIR}/model" "$<TARGET_FILE_DIR:scene-editor>/model"
    COMMAND "${CMAKE_COMMAND}" -E copy_if_different
        "$<TARGET_FILE:SDL2::SDL2>" "$<TARGET_FILE_DIR:scene-editor>"
    VERBATIM
)
