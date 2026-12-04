# zlib
message(STATUS "Adding zlib as subdirectory")
set(ZLIB_BUILD_SHARED OFF CACHE BOOL "Don't build shared zlib libraries")
set(ZLIB_BUILD_STATIC ON CACHE BOOL "Build static zlib library")
set(ZLIB_BUILD_TESTING OFF CACHE BOOL "Don't build zlib examples/tests")
# SET(SOME_EXPAT_OPTION OFF CACHE BOOL "Use some expat option")
add_subdirectory(zlib)
message(STATUS "The final value of zlib_build_shared: ${ZLIB_BUILD_SHARED}")
set(ZLIB_INCLUDE_DIR "$<TARGET_PROPERTY:zlibstatic,INCLUDE_DIRECTORIES>")
set(LIBZ_INCLUDE_DIR "$<TARGET_PROPERTY:zlibstatic,INCLUDE_DIRECTORIES>")
#For the auto-generated zconf.h:
#set(EXTRA_INCLUDE_DIRS "${EXTRA_INCLUDE_DIRS}" "${CMAKE_CURRENT_BINARY_DIR}/zlib/")
set(EXTRA_INCLUDE_DIRS "${EXTRA_INCLUDE_DIRS}" "$<TARGET_PROPERTY:zlibstatic,INCLUDE_DIRECTORIES>")
#message(STATUS "LIBZ_INCLUDE_DIR: ${LIBZ_INCLUDE_DIR}")
message(STATUS "Extra include directories: ${EXTRA_INCLUDE_DIRS}")
set(LIBZ_LIBRARY zlibstatic)
set(ZLIB_LIBRARY "$<TARGET_LINKER_FILE:zlibstatic>" CACHE FILEPATH "zlib static library" FORCE)

# nleq1
message(STATUS "Adding nleq1 as subdirectory")
add_subdirectory(nleq1)
set(NLEQ1_INCLUDE_DIR "$<TARGET_PROPERTY:nleq1,INCLUDE_DIRECTORIES>") # or libsbml

# nleq2
message(STATUS "Adding nleq2 as subdirectory")
add_subdirectory(nleq2)
set(NLEQ2_INCLUDE_DIR "$<TARGET_PROPERTY:nleq2,INCLUDE_DIRECTORIES>")

# bzip
message(STATUS "Adding bzip2 as subdirectory")
add_subdirectory(bzip2)
# these are needed for libsbml
add_library(BZ2::BZ2 ALIAS bz2)
# libsbml's exported config calls find_dependency(BZ2), so install a package of that name
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/bz2-config.cmake"
     "include(\"\${CMAKE_CURRENT_LIST_DIR}/bzip2-config.cmake\")\n")
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/bz2-config.cmake" DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake)
set(LIBBZ_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/bzip2")
set(LIBBZ_LIBRARY bz2)
# bz2 is built in this configure, so skip libsbml's configure-time symbol check
set(LIBBZ_FOUND_SYMBOL TRUE CACHE INTERNAL "bzip2 symbol check skipped")

# f2c: the runtime library (libf2c) that nleq1 and nleq2 link against
message(STATUS "Adding f2c as subdirectory")
add_subdirectory(f2c)

# OpenBLAS: BLAS and LAPACK. LAPACK is built from the C sources that OpenBLAS ships (translated from
# the reference Fortran LAPACK), so no Fortran compiler is needed. Static library only.
message(STATUS "Adding OpenBLAS as subdirectory")
if (APPLE AND CMAKE_OSX_ARCHITECTURES MATCHES ";")
    message(FATAL_ERROR "OpenBLAS cannot be built for several macOS architectures at once \
(CMAKE_OSX_ARCHITECTURES is \"${CMAKE_OSX_ARCHITECTURES}\"). Build one architecture at a time.")
endif ()
set(NOFORTRAN ON CACHE BOOL "OpenBLAS: no Fortran compiler, LAPACK is built from its C sources" FORCE)
set(C_LAPACK ON CACHE BOOL "OpenBLAS: build LAPACK from C sources" FORCE)
set(BUILD_STATIC_LIBS ON CACHE BOOL "OpenBLAS: build the static library" FORCE)
# LAPACKE (the C wrapper around LAPACK) is not used; rr-libstruct/lsLapack.h declares the routines
set(BUILD_WITHOUT_LAPACKE ON CACHE BOOL "OpenBLAS: do not build LAPACKE" FORCE)
if (RR_OPENBLAS_BUILD_CBLAS)
    set(BUILD_WITHOUT_CBLAS OFF CACHE BOOL "OpenBLAS: do not build CBLAS" FORCE)
else ()
    set(BUILD_WITHOUT_CBLAS ON CACHE BOOL "OpenBLAS: do not build CBLAS" FORCE)
endif ()
# runtime CPU selection is what makes one binary run on any CPU of the architecture
# plain MSVC cl cannot build the per-CPU kernels of a dynamic build; clang-cl can
if (RR_OPENBLAS_DYNAMIC_ARCH AND CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|AMD64|aarch64|arm64|ARM64)$"
        AND NOT (MSVC AND NOT CMAKE_C_COMPILER_ID MATCHES "Clang"))
    set(DYNAMIC_ARCH ON CACHE BOOL "OpenBLAS: select the CPU kernels at run time" FORCE)
else ()
    set(DYNAMIC_ARCH OFF CACHE BOOL "OpenBLAS: select the CPU kernels at run time" FORCE)
endif ()
# pin the kernels to a fixed CPU level so the result does not depend on the build machine
if (RR_OPENBLAS_TARGET AND NOT DYNAMIC_ARCH)
    set(TARGET "${RR_OPENBLAS_TARGET}")
elseif (NOT DYNAMIC_ARCH AND MSVC AND NOT CMAKE_C_COMPILER_ID MATCHES "Clang")
    # portable C kernels: the result does not depend on the CPU of the build machine
    set(TARGET GENERIC)
endif ()
# Kernels of a dynamic x86_64 build. OpenBLAS compiles the Zen kernels with AVX512 when the build
# machine has it, and those kernels crash on Zen 1 to 3 CPUs (OpenBLAS issue 6069), so ZEN is left
# out and those CPUs run the HASWELL kernels. The AVX512 kernels stay so that Zen 4 and 5 use them
# and not the HASWELL kernels (OpenBLAS issue 6013). PRESCOTT is always added as the baseline.
# The clang-cl build in .github/workflows/main.yml uses the same list as the non-Apple one here.
if (DYNAMIC_ARCH AND CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|AMD64)$")
    if (APPLE)
        # the AVX512 kernels do not compile in a Debug build with the Apple compiler
        set(NO_AVX512 ON CACHE BOOL "OpenBLAS: do not build the AVX512 kernels" FORCE)
        set(DYNAMIC_LIST NEHALEM SANDYBRIDGE HASWELL)
    else ()
        set(DYNAMIC_LIST NEHALEM SANDYBRIDGE HASWELL SKYLAKEX COOPERLAKE SAPPHIRERAPIDS)
    endif ()
endif ()
if (RR_OPENBLAS_USE_THREAD)
    set(USE_THREAD 1)
else ()
    set(USE_THREAD 0)
    # without locks the single threaded build cannot be called from several threads at once
    set(USE_LOCKING ON CACHE BOOL "OpenBLAS: lock its memory allocator in the single threaded build" FORCE)
endif ()
# only the double precision real and complex routines are used
set(BUILD_SINGLE OFF)
set(BUILD_DOUBLE ON)
set(BUILD_COMPLEX OFF)
set(BUILD_COMPLEX16 ON)
set(BUILD_LAPACK_DEPRECATED OFF CACHE BOOL "OpenBLAS: do not build the deprecated LAPACK routines" FORCE)
# OpenBLAS builds shared libraries if BUILD_SHARED_LIBS is set; only the static one is wanted here
set(_RR_SAVED_BUILD_SHARED_LIBS "${BUILD_SHARED_LIBS}")
set(BUILD_SHARED_LIBS OFF)
if (APPLE)
    # OpenBLAS's macOS static library rule assumes it is the top-level project
    set(CMAKE_PROJECT_OpenBLAS_INCLUDE "${CMAKE_CURRENT_SOURCE_DIR}/openblas-apple-static.cmake")
endif ()
add_subdirectory(OpenBLAS)
unset(CMAKE_PROJECT_OpenBLAS_INCLUDE)
# The Apple linker folds identical code blocks. The OpenBLAS assembly kernels contain identical
# local-label blocks that are reached only by falling through, so folding leaves zeros behind
# (OpenBLAS issue 6089). The option is exported with the target, so every program that links
# OpenBLAS::OpenBLAS gets it.
if (APPLE AND TARGET openblas_static)
    target_link_options(openblas_static INTERFACE "LINKER:-no_deduplicate")
endif ()
unset(TARGET)
unset(DYNAMIC_LIST)
unset(BUILD_SINGLE)
unset(BUILD_DOUBLE)
unset(BUILD_COMPLEX)
unset(BUILD_COMPLEX16)
set(BUILD_SHARED_LIBS "${_RR_SAVED_BUILD_SHARED_LIBS}")
unset(_RR_SAVED_BUILD_SHARED_LIBS)

# check
#set(DONT_INSTALL_WHEN_SUBPROJECT OFF)
#message(STATUS "Adding check as subdirectory")
#add_subdirectory(check)
#set(CHECK_INCLUDE_DIR "$<TARGET_PROPERTY:check,INCLUDE_DIRECTORIES>")

## poco
set(ENABLE_UTIL OFF "Turn off util functions" FORCE)

message(STATUS "Adding poco as subdirectory")
add_subdirectory(poco)

#expat
set (EXPAT_SHARED_LIBS OFF)
set (EXPAT_BUILD_EXAMPLES OFF)
set (EXPAT_BUILD_TESTS OFF)
set (EXPAT_BUILD_TOOLS OFF)
set (EXPAT_BUILD_TOOLS OFF)
if (WITH_STATIC_RUNTIME)
    #expat is overriding this
  set(EXPAT_MSVC_STATIC_CRT ON CACHE BOOL "Use /MT flag (static CRT) when compiling in MSVC" FORCE)
endif()

add_subdirectory(expat/expat)
add_library(EXPAT::EXPAT ALIAS expat)
set(EXPAT_INCLUDE_DIR "$<TARGET_PROPERTY:expat,INCLUDE_DIRECTORIES>" CACHE PATH "Expat incude directory" FORCE)
set(EXPAT_LIBRARY "$<TARGET_LINKER_FILE:expat>" CACHE FILEPATH "Expat library" FORCE)


# libsbml
message(STATUS "Adding libsbml as subdirectory")
set(WITH_EXPAT ON CACHE BOOL "Compile libsbml with the expat library" FORCE)
set(WITH_LIBXML OFF CACHE BOOL "Compile libsbml with libxml (off by default)" FORCE)
if(NOT TARGET ZLIB::ZLIB)
    add_library(ZLIB::ZLIB ALIAS zlibstatic)
endif()
SET(WITH_BZIP2 ON CACHE BOOL "Compile libsbml with bzip2" FORCE)
SET(WITH_ZLIB ON CACHE BOOL "Compile libsbml with zlib" FORCE)
add_subdirectory(libsbml)

# needed because of the weird way libsbml handles the "lib" prefix
if (WIN32)
    set(LIBSBML_TARGET_ID "libsbml-static")
    set(LIBSBML_INCLUDE_DIR "$<TARGET_PROPERTY:libsbml-static,INCLUDE_DIRECTORIES>")
    set(LIBSBML_INCLUDE_DIRS "$<TARGET_PROPERTY:libsbml-static,INCLUDE_DIRECTORIES>")
    set(LIBSBML_LIBRARY "$<TARGET_LINKER_FILE:libsbml-static>" CACHE FILEPATH "libsbml static library" FORCE)
else (WIN32)
    set(LIBSBML_TARGET_ID "sbml-static")
    set(LIBSBML_INCLUDE_DIR "$<TARGET_PROPERTY:sbml-static,INCLUDE_DIRECTORIES>")
    set(LIBSBML_INCLUDE_DIRS "$<TARGET_PROPERTY:sbml-static,INCLUDE_DIRECTORIES>")
    set(LIBSBML_LIBRARY "$<TARGET_LINKER_FILE:sbml-static>" CACHE FILEPATH "libsbml static library" FORCE)
endif (WIN32)

add_dependencies("${LIBSBML_TARGET_ID}" expat zlibstatic bz2)
set(FIND_LIBSBML OFF CACHE BOOL "Find libsbml." FORCE)

## rr-libstruct
message(STATUS "Adding rr-libstruct as subdirectory")
add_subdirectory(rr-libstruct)
add_dependencies(rr-libstruct-static "${LIBSBML_TARGET_ID}")

#
# SuiteSparse: only KLU and what it needs (SuiteSparse_config, AMD, COLAMD, BTF), for the sparse
# direct solver KLU of sundials. KLU is built without CHOLMOD, so there is no BLAS/LAPACK and no
# GPL code, and without OpenMP and the demos. Static libraries only.
if (RR_BUILD_KLU)
    if (CMAKE_VERSION VERSION_LESS 3.23)
        message(FATAL_ERROR "SuiteSparse needs CMake 3.23 or later (CMake ${CMAKE_VERSION} was found). \
Use a newer CMake or turn off RR_BUILD_KLU.")
    endif ()
    message(STATUS "Adding SuiteSparse (KLU) as subdirectory")
    set(SUITESPARSE_ENABLE_PROJECTS "suitesparse_config;amd;colamd;btf;klu" CACHE STRING "SuiteSparse projects to build" FORCE)
    set(KLU_USE_CHOLMOD OFF CACHE BOOL "Build KLU without CHOLMOD" FORCE)
    set(SUITESPARSE_USE_OPENMP OFF CACHE BOOL "Do not use OpenMP in SuiteSparse" FORCE)
    set(SUITESPARSE_USE_FORTRAN OFF CACHE BOOL "Do not use Fortran in SuiteSparse" FORCE)
    set(SUITESPARSE_USE_PYTHON OFF CACHE BOOL "Do not build the SuiteSparse Python interfaces" FORCE)
    set(SUITESPARSE_DEMOS OFF CACHE BOOL "Do not build the SuiteSparse demos" FORCE)
    # only CHOLMOD, UMFPACK, SPQR and ParU need a BLAS; KLU, AMD, COLAMD and BTF do not
    set(SUITESPARSE_REQUIRE_BLAS OFF CACHE BOOL "Do not require a BLAS" FORCE)
    set(BUILD_STATIC_LIBS ON CACHE BOOL "Build static SuiteSparse libraries" FORCE)

    # SuiteSparse builds shared libraries by default, here only static ones
    set(_RR_SAVED_BUILD_SHARED_LIBS "${BUILD_SHARED_LIBS}")
    set(BUILD_SHARED_LIBS OFF)
    # Without a BLAS, SuiteSparse_config still reads BLA_VENDOR (SuiteSparse__blas_threading.cmake) and
    # fails on an empty value. Give it a name that is neither Intel nor OpenBLAS; nothing here uses a BLAS.
    set(BLA_VENDOR "Generic")
    # SuiteSparse's root CMakeLists.txt looks for its modules below CMAKE_SOURCE_DIR, which is this
    # project's root when it is a subdirectory
    set(_RR_SAVED_MODULE_PATH "${CMAKE_MODULE_PATH}")
    list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/SuiteSparse/SuiteSparse_config/cmake_modules")
    add_subdirectory(SuiteSparse)
    unset(BLA_VENDOR)
    set(CMAKE_MODULE_PATH "${_RR_SAVED_MODULE_PATH}")
    unset(_RR_SAVED_MODULE_PATH)
    set(BUILD_SHARED_LIBS "${_RR_SAVED_BUILD_SHARED_LIBS}")
    unset(_RR_SAVED_BUILD_SHARED_LIBS)

    # SuiteSparse defines its SuiteSparse:: aliases in its own directory scope. sundials looks for
    # SuiteSparse::KLU and SuiteSparse::AMD (cmake/tpl/FindKLU.cmake), so define them here.
    add_library(SuiteSparse::SuiteSparseConfig ALIAS SuiteSparseConfig_static)
    add_library(SuiteSparse::AMD ALIAS AMD_static)
    add_library(SuiteSparse::COLAMD ALIAS COLAMD_static)
    add_library(SuiteSparse::BTF ALIAS BTF_static)
    add_library(SuiteSparse::KLU ALIAS KLU_static)

    # sundials tries find_package(KLU CONFIG) first. Point it at a folder without a KLU package, so
    # that a KLU installed on the build machine is not mixed with the one built here.
    set(KLU_DIR "${CMAKE_CURRENT_BINARY_DIR}/no-installed-KLU" CACHE PATH "No installed KLU is used" FORCE)

    set(SUNDIALS_ENABLE_KLU ON CACHE BOOL "Enable KLU support" FORCE)
    # the compatibility check compiles against KLU, which is not built yet at configure time
    set(SUNDIALS_ENABLE_KLU_CHECKS OFF CACHE BOOL "Enable KLU compatibility checks" FORCE)
endif ()

#
## sundials
message(STATUS "Adding sundials as subdirectory")
# sundials handles the BUILD_SHARED_LIBS variable
# differently to most other packages - they also have a
# BUILD_STATIC_LIBS variable. Since we only want static for sundials,
# if BUILD_SHARED_LIBS, temporarily turn it off for sundials then turn back on
if (${BUILD_SHARED_LIBS})
    # temporarily turn off build_shared_libs FOR SUNDIALS WE ONLY WANT STATIC
    set(BUILD_SHARED_LIBS OFF)
    set(_TEMP_NO_SHARED_LIBS ON) # marker of shared lib needs turning on
endif ()

# sundials options
set(BUILD_ARKODE OFF)
set(BUILD_CVODES ON)
set(BUILD_IDA OFF)
set(BUILD_IDAS OFF)
set(BUILD_KINSOL ON)
set(BUILD_CVODE ON)
set(EXAMPLES_ENABLE_C OFF)
set(EXAMPLES_INSTALL OFF)

add_subdirectory(sundials)

# turn BUILD_SHARED_LIBS back on, if it was on before
if (_TEMP_NO_SHARED_LIBS)
    set(BUILD_SHARED_LIBS ON)
endif ()
unset(_TEMP_NO_SHARED_LIBS) # clean up temp variable


# libNuML
message(STATUS "Adding NuML/libnuml as subdirectory")

set(EXTRA_INCLUDE_DIRS "${EXTRA_INCLUDE_DIRS}" "${CMAKE_BINARY_DIR}/third_party/libsbml/src" "${CMAKE_BINARY_DIR}/third_party/libsbml" "${CMAKE_BINARY_DIR}/third_party/NuML/libnuml/src" "${CMAKE_BINARY_DIR}/third_party/NuML/libnuml" "${CMAKE_BINARY_DIR}/third_party/NuML/libnuml/src/numl" "${LIBSBML_INCLUDE_DIR}")
set(BUILD_TESTS OFF CACHE BOOL "Find libsbml." FORCE)


set(EXTRA_LIBS "$<TARGET_LINKER_FILE:expat>" "$<TARGET_LINKER_FILE:zlibstatic>")
set(LIBSBML_LIBRARY_NAME "${LIBSBML_LIBRARY}")

add_subdirectory(NuML/libnuml)

# needed because of the weird way libsbml-modeled makefiles handle the "lib" prefix
if (WIN32)
    set(LIBNUML_TARGET_ID "libnuml-static")
    set(LIBNUML_TARGET_ID_NS "libnuml")
    set(LIBNUML_INCLUDE_DIRS "$<TARGET_PROPERTY:libnuml-static,INCLUDE_DIRECTORIES>")
    set(LIBNUML_LIBRARY "$<TARGET_LINKER_FILE:libnuml-static>" CACHE FILEPATH "libnuml library" FORCE)
else (WIN32)
    set(LIBNUML_TARGET_ID "numl-static")
    set(LIBNUML_TARGET_ID_NS "numl")
    set(LIBNUML_INCLUDE_DIR "$<TARGET_PROPERTY:numl-static,INCLUDE_DIRECTORIES>")
    set(LIBNUML_LIBRARY "$<TARGET_LINKER_FILE:numl-static>" CACHE FILEPATH "libnuml library" FORCE)
endif (WIN32)


add_dependencies(${LIBNUML_TARGET_ID} "${LIBSBML_TARGET_ID}")
#add_dependencies(${LIBNUML_TARGET_ID_NS} "${LIBSBML_TARGET_ID}")
set(FIND_LIBNUML OFF CACHE BOOL "Find libsbml." FORCE)


# libSEDML
message(STATUS "Adding libSEDML as subdirectory")

set(LIBSBML_INCLUDE_DIR "${CMAKE_BINARY_DIR}/third_party/libsbml/src")
set(LIBNUML_INCLUDE_DIR "${CMAKE_BINARY_DIR}/third_party/NuML/libnuml/src")
set(LIBNUML_LIBRARY_NAME "${LIBNUML_LIBRARY}")
set(EXTRA_INCLUDE_DIRS "${EXTRA_INCLUDE_DIRS}" "${LIBSBML_INCLUDE_DIRS}" "${LIBNUML_INCLUDE_DIRS}" "${CMAKE_SOURCE_DIR}/third_party/NuML/libnuml/src")
add_subdirectory(libSEDML)

# needed because of the weird way libsbml-modeled makefiles handle the "lib" prefix
if (WIN32)
    set(LIBSEDML_TARGET_ID "libsedml-static")
    set(LIBSEDML_TARGET_ID_NS "libsedml")
    set(LIBSEDML_INCLUDE_DIR "$<TARGET_PROPERTY:libsedml-static,INCLUDE_DIRECTORIES>")
    set(LIBSEDML_LIBRARY "$<TARGET_LINKER_FILE:libsedml-static>" CACHE FILEPATH "libsedml library" FORCE)
else (WIN32)
    set(LIBSEDML_TARGET_ID "sedml-static")
    set(LIBSEDML_TARGET_ID_NS "sedml")
    set(LIBSEDML_INCLUDE_DIR "$<TARGET_PROPERTY:sedml-static,INCLUDE_DIRECTORIES>")
    set(LIBSEDML_LIBRARY "$<TARGET_LINKER_FILE:sedml-static>" CACHE FILEPATH "libsedml library" FORCE)
endif (WIN32)


add_dependencies("${LIBSEDML_TARGET_ID}" "${LIBSBML_TARGET_ID}" "${LIBNUML_TARGET_ID}")
#add_dependencies("${LIBSEDML_TARGET_ID_NS}" "${LIBSBML_TARGET_ID}" "${LIBNUML_TARGET_ID}")


# SBMLNetwork
message(STATUS "Adding SBMLNetwork as subdirectory")
set(DEPENDENCIES_INCLUDE_DIR "${CMAKE_SOURCE_DIR}/third_party/libsbml/src" "${CMAKE_BINARY_DIR}/third_party/libsbml/src")
set(BUILD_SHARED_LIBS OFF CACHE BOOL "Build the dynamic version of the library" FORCE)
add_subdirectory(SBMLNetwork)
set(SBMLNETWORK_TARGET_ID "sbmlnetwork-static")
add_dependencies(${SBMLNETWORK_TARGET_ID} "${LIBSBML_TARGET_ID}" expat zlibstatic)




#From https://stackoverflow.com/questions/37434946/how-do-i-iterate-over-all-cmake-targets-programmatically
function(get_all_targets var)
    set(targets)
    get_all_targets_recursive(targets ${CMAKE_CURRENT_SOURCE_DIR})
    set(${var} ${targets} PARENT_SCOPE)
endfunction()

macro(get_all_targets_recursive targets dir)
    get_property(subdirectories DIRECTORY ${dir} PROPERTY SUBDIRECTORIES)
    foreach(subdir ${subdirectories})
        get_all_targets_recursive(${targets} ${subdir})
    endforeach()

    get_property(current_targets DIRECTORY ${dir} PROPERTY BUILDSYSTEM_TARGETS)
    list(APPEND ${targets} ${current_targets})
endmacro()

get_all_targets(all_targets)
message(STATUS "All targets: ${all_targets}")

set(BUILD_TESTS OFF CACHE BOOL "Build tests" FORCE)

## https://stackoverflow.com/questions/32183975/how-to-print-all-the-properties-of-a-target-in-cmake/56738858#56738858
## https://stackoverflow.com/a/56738858/3743145

## Get all properties that cmake supports
execute_process(COMMAND cmake --help-property-list OUTPUT_VARIABLE CMAKE_PROPERTY_LIST)
## Convert command output into a CMake list
STRING(REGEX REPLACE ";" "\\\\;" CMAKE_PROPERTY_LIST "${CMAKE_PROPERTY_LIST}")
STRING(REGEX REPLACE "\n" ";" CMAKE_PROPERTY_LIST "${CMAKE_PROPERTY_LIST}")

list(REMOVE_DUPLICATES CMAKE_PROPERTY_LIST)

function(print_target_properties tgt)
    if(NOT TARGET ${tgt})
      message("There is no target named '${tgt}'")
      return()
    endif()

    foreach (prop ${CMAKE_PROPERTY_LIST})
        string(REPLACE "<CONFIG>" "${CMAKE_BUILD_TYPE}" prop ${prop})
        get_target_property(propval ${tgt} ${prop})
        if (propval)
            message ("${tgt} ${prop} = ${propval}")
        endif()
    endforeach(prop)
endfunction(print_target_properties)

#cmake_language(CALL print_target_properties zlib)
#cmake_language(CALL print_target_properties zlibstatic)
#cmake_language(CALL print_target_properties expat)



message(STATUS "Extra libs: ${EXTRA_LIBS}")
message(STATUS "Extra include dirs: ${EXTRA_INCLUDE_DIRS}")
message(STATUS "libsbml library name: ${LIBSBML_LIBRARY_NAME}")