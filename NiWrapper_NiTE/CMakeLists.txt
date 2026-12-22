cmake_minimum_required(VERSION 3.12)

project(NiWrapper_NiTE)

if(MSVC)
    set(CMAKE_MSVC_RUNTIME_LIBRARY
        $<$<CONFIG:Debug>:MultiThreadedDebug>      # /MTd
        $<$<CONFIG:Release>:MultiThreaded>         # /MT
        $<$<CONFIG:RelWithDebInfo>:MultiThreaded>  # /MT
        $<$<CONFIG:MinSizeRel>:MultiThreaded>      # /MT
    )
endif()

file(GLOB NIWRAPPER_HDR "include/*.h")
file(GLOB NIWRAPPER_SRC "src/*.cpp")

# ----------------------- OpenNI and NiTE ----------------------
set(OPENNI_ROOT "${CMAKE_CURRENT_LIST_DIR}/../vendor/OpenNI")
set(OPENNI_INCLUDE_DIR "${OPENNI_ROOT}/Include")

set(NITE_ROOT "${CMAKE_CURRENT_LIST_DIR}/../vendor/NiTE")
set(NITE_INCLUDE_DIR "${NITE_ROOT}/Include")

if(MSVC)
    function(ensure_import_lib LIB_NAME DLL_PATH EXISTING_LIB OUT_VAR)
        if(EXISTS "${EXISTING_LIB}")
            set(${OUT_VAR} "${EXISTING_LIB}" PARENT_SCOPE)
            return()
        endif()
        set(GEN_LIB "${CMAKE_CURRENT_BINARY_DIR}/${LIB_NAME}.lib")
        set(GEN_DEF "${CMAKE_CURRENT_BINARY_DIR}/${LIB_NAME}.def")
        get_filename_component(MSVC_BIN_DIR "${CMAKE_CXX_COMPILER}" DIRECTORY)
        execute_process(
            COMMAND "${MSVC_BIN_DIR}/dumpbin.exe" /EXPORTS "${DLL_PATH}"
            OUTPUT_VARIABLE DUMPBIN_OUT
            RESULT_VARIABLE DUMPBIN_RES
        )
        if(NOT DUMPBIN_RES EQUAL 0)
            message(FATAL_ERROR "Failed to run dumpbin on ${DLL_PATH}")
        endif()
        file(WRITE "${GEN_DEF}" "LIBRARY ${LIB_NAME}\nEXPORTS\n")
        string(REGEX MATCHALL "[0-9]+[ \t]+[0-9A-Fa-f]+[ \t]+[0-9A-Fa-f]+[ \t]+([A-Za-z0-9_@?$]+)" EXPORT_LINES "${DUMPBIN_OUT}")
        foreach(LINE ${EXPORT_LINES})
            string(REGEX REPLACE ".*[ \t]+([A-Za-z0-9_@?$]+)$" "\\1" SYM "${LINE}")
            file(APPEND "${GEN_DEF}" "    ${SYM}\n")
        endforeach()
        execute_process(
            COMMAND "${MSVC_BIN_DIR}/lib.exe" /NOLOGO /MACHINE:X64 "/DEF:${GEN_DEF}" "/OUT:${GEN_LIB}"
            RESULT_VARIABLE LIB_RES
        )
        if(NOT LIB_RES EQUAL 0)
            message(FATAL_ERROR "Failed to generate ${GEN_LIB}")
        endif()
        set(${OUT_VAR} "${GEN_LIB}" PARENT_SCOPE)
    endfunction()

    ensure_import_lib("OpenNI2" "${OPENNI_ROOT}/Redist/OpenNI2.dll" "${OPENNI_ROOT}/Lib/OpenNI2.lib" OPENNI2_LIB)
    ensure_import_lib("NiTE2" "${NITE_ROOT}/Redist/NiTE2.dll" "${NITE_ROOT}/Lib/NiTE2.lib" NITE2_LIB)
else()
    link_directories("${OPENNI_ROOT}/Lib")
    link_directories("${OPENNI_ROOT}/Redist")
    link_directories("${NITE_ROOT}/Lib")
    link_directories("${NITE_ROOT}/Redist")
    set(OPENNI2_LIB OpenNI2)
    set(NITE2_LIB NiTE2)
endif()
# --------------------------------------------------------------

add_library(NiWrapper_NiTE SHARED ${NIWRAPPER_SRC} ${NIWRAPPER_HDR})

target_include_directories(NiWrapper_NiTE PRIVATE "${OPENNI_INCLUDE_DIR}" "${NITE_INCLUDE_DIR}")
target_include_directories(NiWrapper_NiTE PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/include")

target_link_libraries(NiWrapper_NiTE PRIVATE "${OPENNI2_LIB}" "${NITE2_LIB}")

if(UNIX AND NOT APPLE)
    set_target_properties(NiWrapper_NiTE PROPERTIES
        BUILD_RPATH "$ORIGIN"
        INSTALL_RPATH "$ORIGIN"
        BUILD_WITH_INSTALL_RPATH TRUE
    )
    # Use DT_RPATH (transitive) rather than DT_RUNPATH so libNiTE2.so also finds libOpenNI2.so in $ORIGIN
    target_link_options(NiWrapper_NiTE PRIVATE "-Wl,--disable-new-dtags")
endif()
