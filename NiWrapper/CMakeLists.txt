cmake_minimum_required(VERSION 3.12)

project(NiWrapper)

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

# ----------------------- OpenNI -------------------------------
set(OPENNI_ROOT "${CMAKE_CURRENT_LIST_DIR}/../vendor/OpenNI")
set(OPENNI_INCLUDE_DIR "${OPENNI_ROOT}/Include")

if(MSVC)
    set(OPENNI2_LIB "${OPENNI_ROOT}/Lib/OpenNI2.lib")
    if(NOT EXISTS "${OPENNI2_LIB}")
        set(OPENNI2_LIB "${CMAKE_CURRENT_BINARY_DIR}/OpenNI2.lib")
        set(OPENNI2_DLL "${OPENNI_ROOT}/Redist/OpenNI2.dll")
        set(OPENNI2_DEF "${CMAKE_CURRENT_BINARY_DIR}/OpenNI2.def")
        get_filename_component(MSVC_BIN_DIR "${CMAKE_CXX_COMPILER}" DIRECTORY)
        execute_process(
            COMMAND "${MSVC_BIN_DIR}/dumpbin.exe" /EXPORTS "${OPENNI2_DLL}"
            OUTPUT_VARIABLE DUMPBIN_OUT
            RESULT_VARIABLE DUMPBIN_RES
        )
        if(NOT DUMPBIN_RES EQUAL 0)
            message(FATAL_ERROR "Failed to run dumpbin on ${OPENNI2_DLL}")
        endif()
        file(WRITE "${OPENNI2_DEF}" "LIBRARY OpenNI2\nEXPORTS\n")
        string(REGEX MATCHALL "[0-9]+[ \t]+[0-9A-Fa-f]+[ \t]+[0-9A-Fa-f]+[ \t]+([A-Za-z0-9_@?$]+)" EXPORT_LINES "${DUMPBIN_OUT}")
        foreach(LINE ${EXPORT_LINES})
            string(REGEX REPLACE ".*[ \t]+([A-Za-z0-9_@?$]+)$" "\\1" SYM "${LINE}")
            file(APPEND "${OPENNI2_DEF}" "    ${SYM}\n")
        endforeach()
        execute_process(
            COMMAND "${MSVC_BIN_DIR}/lib.exe" /NOLOGO /MACHINE:X64 "/DEF:${OPENNI2_DEF}" "/OUT:${OPENNI2_LIB}"
            RESULT_VARIABLE LIB_RES
        )
        if(NOT LIB_RES EQUAL 0)
            message(FATAL_ERROR "Failed to generate ${OPENNI2_LIB}")
        endif()
    endif()
else()
    link_directories("${OPENNI_ROOT}/Lib")
    link_directories("${OPENNI_ROOT}/Redist")
    set(OPENNI2_LIB OpenNI2)
endif()
# --------------------------------------------------------------

add_library(NiWrapper SHARED ${NIWRAPPER_SRC} ${NIWRAPPER_HDR})

target_include_directories(NiWrapper PRIVATE "${OPENNI_INCLUDE_DIR}")
target_include_directories(NiWrapper PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/include")

target_link_libraries(NiWrapper PRIVATE "${OPENNI2_LIB}")

if(UNIX AND NOT APPLE)
    set_target_properties(NiWrapper PROPERTIES
        BUILD_RPATH "$ORIGIN"
        INSTALL_RPATH "$ORIGIN"
        BUILD_WITH_INSTALL_RPATH TRUE
    )
    # Use DT_RPATH (transitive) rather than DT_RUNPATH so child libs also resolve from $ORIGIN
    target_link_options(NiWrapper PRIVATE "-Wl,--disable-new-dtags")
endif()
