cmake_minimum_required (VERSION 3.24.0)

# Adjust CMake's module path.
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/cmake/")

#----------
# Settings
#----------

option(ENABLE_PARALLEL "Enables parallel I/O" OFF)
option(ENABLE_PNETCDF  "Enables Parallel-NetCDF for parallel I/O" OFF)
option(ENABLE_FORTRAN  "Enables NetCDF Fortran API" OFF)

if (NOT ENABLE_PARALLEL AND ENABLE_PNETCDF)
  message(FATAL_ERROR "PNetCDF cannot be enabled for serial I/O. Enable parallel I/O to continue.")
endif()

# PNetCDF uses the "classic" (non-HDF5) NetCDF format
set(ENABLE_NETCDF_CLASSIC ${ENABLE_PNETCDF})

project(ncbuilder)
enable_language(C)
enable_language(Fortran)

#set(BUILD_SHARED_LIBS OFF)
if (BUILD_SHARED_LIBS)
  set(LIB_SUFFIX ${CMAKE_SHARED_LIBRARY_SUFFIX})
else()
  set(LIB_SUFFIX ${CMAKE_STATIC_LIBRARY_SUFFIX})
endif()

# Report the installation prefix.
message(STATUS "Installation prefix is ${CMAKE_INSTALL_PREFIX}")

# Include the binary directory in the header file search path,
# since it's where we place the third-party libraries.
include_directories("${PROJECT_BINARY_DIR}")
include_directories("${PROJECT_BINARY_DIR}/include")
link_directories("${PROJECT_BINARY_DIR}/lib")

# Okay, let's do it!
include(ExternalProject)
include_directories(${CMAKE_BINARY_DIR}/include)

# Create canonical top-level directories in the build directory.
#foreach(dir include;lib;bin;share)
#  set(top_level_dir ${CMAKE_BINARY_DIR}/${dir})
#  if (NOT EXISTS ${top_level_dir})
#    execute_process(COMMAND ${CMAKE_COMMAND} -E make_directory ${top_level_dir})
#  endif()
#endforeach()

# The NetCDF libraries use installation paths that adhere to GNU Coding Standards.
# In the logic for these libraries below, you'll see CMAKE_INSTALL_LIBPATH,
# which expands to either `lib` or `lib64`, because why make anything simple???
# https://cmake.org/cmake/help/latest/module/GNUInstallDirs.html
include(GNUInstallDirs)

if (NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Debug)
endif()

if (ENABLE_PARALLEL)
  if (ENABLE_FORTRAN)
    find_package(MPI COMPONENTS C Fortran REQUIRED)
  else()
    find_package(MPI COMPONENTS C REQUIRED)
  endif()
  set(CMAKE_C_COMPILER ${MPI_C_COMPILER})
  set(CMAKE_C_FLAGS ${MPI_C_COMPILE_OPTIONS})
  include_directories(${MPI_C_INCLUDE_DIRS})
  if (ENABLE_FORTRAN)
    set(CMAKE_Fortran_COMPILER ${MPI_Fortran_COMPILER})
    set(CMAKE_Fortran_FLAGS ${MPI_Fortran_COMPILE_OPTIONS})
    include_directories(${MPI_Fortran_INCLUDE_DIRS})
  endif()
endif()

message(STATUS "Generating project files in build directory: ${PROJECT_BINARY_DIR}")
message(STATUS "C compiler is ${CMAKE_C_COMPILER} (${CMAKE_C_COMPILER_ID} ${CMAKE_C_COMPILER_VERSION})")
message(STATUS "Fortran compiler is ${CMAKE_Fortran_COMPILER} (${CMAKE_Fortran_COMPILER_ID} ${CMAKE_Fortran_COMPILER_VERSION})")

message(STATUS "Configuring NetCDF and Friends")

if (ENABLE_PNETCDF)
  if (BUILD_SHARED_LIBS)
    add_library(pnetcdf SHARED IMPORTED GLOBAL)
  else()
    add_library(pnetcdf STATIC IMPORTED GLOBAL)
  endif()
  set_target_properties(pnetcdf PROPERTIES IMPORTED_LOCATION ${CMAKE_BINARY_DIR}/lib/libpnetcdf${LIB_SUFFIX})
  set(PNETCDF_VERSION 1.14.1)
  set(PNETCDF_DOWNLOAD_URL https://parallel-netcdf.github.io/Release/pnetcdf-${PNETCDF_VERSION}.tar.gz)
  set(PNETCDF_MD5 1aaf6c97eb61b59bc374851f230ee9dd)
  ExternalProject_Add(pnetcdf_proj
    PREFIX ${CMAKE_CURRENT_BINARY_DIR}/pnetcdf
    DOWNLOAD_DIR ${CMAKE_SOURCE_DIR}/downloads
    DOWNLOAD_NAME pnetcdf.tar.gz
    SOURCE_DIR ${CMAKE_CURRENT_BINARY_DIR}/pnetcdf-src
    BUILD_IN_SOURCE TRUE
    INSTALL_DIR ${CMAKE_INSTALL_PREFIX}
    URL ${PNETCDF_DOWNLOAD_URL}
    URL_MD5 ${PNETCDF_MD5}
    CONFIGURE_COMMAND env CC=${CMAKE_C_COMPILER} ./configure --prefix=${CMAKE_INSTALL_PREFIX}
    LOG_CONFIGURE TRUE
    BUILD_COMMAND make -j8
    LOG_BUILD TRUE
    INSTALL_COMMAND make install
    LOG_INSTALL TRUE
    LOG_OUTPUT_ON_FAILURE TRUE
    BUILD_BYPRODUCTS ${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}/libpnetcdf${LIB_SUFFIX}
  )
  add_dependencies(pnetcdf pnetcdf_proj)
  set(NETCDF_DEPS pnetcdf)
endif()

if (NOT ENABLE_NETCDF_CLASSIC) # HDF5-powered NetCDF
  # zlib -- file compression
  if (BUILD_SHARED_LIBS)
    add_library(z SHARED IMPORTED GLOBAL)
  else()
    add_library(z STATIC IMPORTED GLOBAL)
  endif()
  set_target_properties(z PROPERTIES IMPORTED_LOCATION ${CMAKE_BINARY_DIR}/lib/libz${LIB_SUFFIX})
  set(ZLIB_VERSION 1.3.1)
  set(ZLIB_DOWNLOAD_URL https://github.com/madler/zlib/archive/refs/tags/v${ZLIB_VERSION}.zip)
  set(ZLIB_MD5 1aaf6c97eb61b59bc374851f230ee9dd)
  set(ZLIB_CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=${CMAKE_INSTALL_PREFIX}
    -DCMAKE_C_COMPILER=${CMAKE_C_COMPILER}
    -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
    -G "${CMAKE_GENERATOR}"
    -DBUILD_SHARED_LIBS=${BUILD_SHARED_LIBS}
  )
  ExternalProject_Add(zlib_proj
    PREFIX ${CMAKE_CURRENT_BINARY_DIR}/zlib
    DOWNLOAD_DIR ${CMAKE_SOURCE_DIR}/downloads
    DOWNLOAD_NAME zlib.zip
    SOURCE_DIR ${CMAKE_CURRENT_BINARY_DIR}/zlib-src
    BINARY_DIR ${CMAKE_CURRENT_BINARY_DIR}/zlib-bld
    INSTALL_DIR ${CMAKE_INSTALL_PREFIX}
    URL ${ZLIB_DOWNLOAD_URL}
    URL_MD5 ${ZLIB_MD5}
    CMAKE_ARGS ${ZLIB_CMAKE_ARGS}
    LOG_CONFIGURE TRUE
    BUILD_COMMAND ${CMAKE_MAKE_PROGRAM}
    LOG_BUILD TRUE
    INSTALL_COMMAND ${CMAKE_MAKE_PROGRAM} install
    LOG_INSTALL TRUE
    LOG_OUTPUT_ON_FAILURE TRUE
    BUILD_BYPRODUCTS ${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_LIBDIR}/libz${LIB_SUFFIX}
  )

  # HDF5
  if (BUILD_SHARED_LIBS)
    add_library(hdf5 SHARED IMPORTED GLOBAL)
    add_library(hdf5_hl SHARED IMPORTED GLOBAL)
  else()
    add_library(hdf5 STATIC IMPORTED GLOBAL)
    add_library(hdf5_hl STATIC IMPORTED GLOBAL)
  endif()
  if (CMAKE_BUILD_TYPE STREQUAL "Debug")
    set(HDF5_LIBRARY ${CMAKE_BINARY_DIR}/lib/libhdf5_debug${LIB_SUFFIX})
    set(HDF5_HL_LIBRARY ${CMAKE_BINARY_DIR}/lib/libhdf5_hl_debug${LIB_SUFFIX})
  else()
    set(HDF5_LIBRARY ${CMAKE_BINARY_DIR}/lib/libhdf5${LIB_SUFFIX})
    set(HDF5_HL_LIBRARY ${CMAKE_BINARY_DIR}/lib/libhdf5_hl${LIB_SUFFIX})
  endif()
  set_target_properties(hdf5 PROPERTIES IMPORTED_LOCATION ${HDF5_LIBRARY})
  set_target_properties(hdf5_hl PROPERTIES IMPORTED_LOCATION ${HDF5_HL_LIBRARY})
  set(HDF5_VERSION 1.14.4.3)
  set(HDF5_DOWNLOAD_URL https://github.com/HDFGroup/hdf5/archive/refs/tags/hdf5_${HDF5_VERSION}.zip)
  set(HDF5_MD5 bc987d22e787290127aacd7b99b4f31e)
  set(HDF5_CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=${CMAKE_INSTALL_PREFIX}
    -DCMAKE_C_COMPILER=${CMAKE_C_COMPILER}
    -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
    -DBUILD_STATIC_LIBS=ON
    -DBUILD_SHARED_LIBS=${BUILD_SHARED_LIBS}
    -DBUILD_TESTING=OFF
    -DHDF5_ENABLE_PARALLEL=ON
    -DHDF5_ENABLE_NONSTANDARD_FEATURES=OFF
    -DHDF5_ENABLE_SZIP_SUPPORT=OFF
    -DHDF5_ENABLE_Z_LIB_SUPPORT=ON
    -DH5_ZLIB_HEADER=zlib.h
    -DZLIB_INCLUDE_DIR=${CMAKE_BINARY_DIR}/include
    -DHDF5_BUILD_CPP_LIB=OFF
    -DHDF5_BUILD_EXAMPLES=OFF
    -DHDF5_BUILD_FORTRAN=OFF
    -DHDF5_BUILD_HL_LIB=ON
    -DHDF5_BUILD_JAVA=OFF
    -DHDF5_BUILD_TOOLS=OFF
    -DHDF5_BUILD_GENERATORS=OFF
    -G "${CMAKE_GENERATOR}"
  )
  ExternalProject_Add(hdf5_proj
    PREFIX ${CMAKE_CURRENT_BINARY_DIR}/hdf5
    DOWNLOAD_DIR ${CMAKE_SOURCE_DIR}/downloads
    DOWNLOAD_NAME hdf5.zip
    SOURCE_DIR ${CMAKE_CURRENT_BINARY_DIR}/hdf5-src
    BINARY_DIR ${CMAKE_CURRENT_BINARY_DIR}/hdf5-bld
    INSTALL_DIR ${CMAKE_BINARY_DIR}
    URL ${HDF5_DOWNLOAD_URL}
    URL_MD5 ${HDF5_MD5}
    CMAKE_ARGS ${HDF5_CMAKE_ARGS}
    DEPENDS zlib_proj
    LOG_CONFIGURE TRUE
    BUILD_COMMAND ${CMAKE_MAKE_PROGRAM}
    LOG_BUILD TRUE
    INSTALL_COMMAND ${CMAKE_MAKE_PROGRAM} install
    LOG_INSTALL TRUE
    LOG_OUTPUT_ON_FAILURE TRUE
    BUILD_BYPRODUCTS ${HDF5_LIBRARY} ${HDF5_HL_LIBRARY}
  )
  add_dependencies(hdf5 hdf5_proj)
  set(NETCDF_DEPS hdf5)
endif()
  
# NetCDF C library
if (BUILD_SHARED_LIBS)
  add_library(netcdf SHARED IMPORTED GLOBAL)
else()
  add_library(netcdf STATIC IMPORTED GLOBAL)
endif()
set(NETCDF_C_LIBRARY ${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_LIBDIR}/libnetcdf${LIB_SUFFIX})
set_target_properties(netcdf PROPERTIES IMPORTED_LOCATION ${NETCDF_C_LIBRARY})
set(NETCDF_VERSION 4.9.3)
set(NETCDF_DOWNLOAD_URL https://github.com/Unidata/netcdf-c/archive/refs/tags/v${NETCDF_VERSION}.zip)
set(NETCDF_MD5 bbf04609082d1a0e987e57b3daea46b0)
set(NETCDF_CMAKE_ARGS
  -DCMAKE_INSTALL_PREFIX=${CMAKE_INSTALL_PREFIX}
  -DCMAKE_C_COMPILER=${CMAKE_C_COMPILER}
  -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
  -DBUILD_SHARED_LIBS=${BUILD_SHARED_LIBS}
  -DBUILD_UTILITIES=ON
  -DENABLE_BYTERANGE=OFF
  -DENABLE_CDF5=OFF
  -DENABLE_DAP=OFF
  -DENABLE_EXAMPLES=OFF
  -DENABLE_LIBXML=OFF
  -DENABLE_MMAP=OFF
  -DENABLE_NCZARR=OFF
  -DENABLE_NETCDF4=ON
  -DENABLE_PARALLEL_TESTS=OFF
  -DENABLE_PLUGINS=OFF
  -DENABLE_PNETCDF=${ENABLE_PNETCDF}
  -DENABLE_TESTS=OFF
  -G "${CMAKE_GENERATOR}"
)
if (NOT ENABLE_NETCDF_CLASSIC)
  set(NETCDF_CMAKE_ARGS ${NETCDF_CMAKE_ARGS}
    -DENABLE_HDF5=ON
    -DENABLE_PARALLEL4=ON
    -DHDF5_C_LIBRARY:FILEPATH=${HDF5_LIBRARY}
    -DHDF5_HL_LIBRARY:FILEPATH=${HDF5_HL_LIBRARY}
    -DHDF5_INCLUDE_DIR:PATH=${CMAKE_BINARY_DIR}/include
  )
endif()
ExternalProject_Add(netcdf_proj
  PREFIX ${CMAKE_CURRENT_BINARY_DIR}/netcdf-c
  DOWNLOAD_DIR ${CMAKE_SOURCE_DIR}/downloads
  DOWNLOAD_NAME netcdf-c.zip
  SOURCE_DIR ${CMAKE_CURRENT_BINARY_DIR}/netcdf-c-src
  BINARY_DIR ${CMAKE_CURRENT_BINARY_DIR}/netcdf-c-bld
  INSTALL_DIR ${CMAKE_INSTALL_PREFIX}
  URL ${NETCDF_DOWNLOAD_URL}
  URL_MD5 ${NETCDF_MD5}
  DEPENDS ${NETCDF_DEPS}
  CMAKE_ARGS ${NETCDF_CMAKE_ARGS}
  LOG_CONFIGURE TRUE
  BUILD_COMMAND ${CMAKE_MAKE_PROGRAM}
  LOG_BUILD TRUE
  INSTALL_COMMAND ${CMAKE_MAKE_PROGRAM} install
  LOG_INSTALL TRUE
  LOG_OUTPUT_ON_FAILURE TRUE
  BUILD_BYPRODUCTS ${NETCDF_C_LIBRARY}
)
add_dependencies(netcdf netcdf_proj)

# NetCDF Fortran library
if (BUILD_SHARED_LIBS)
  add_library(netcdff SHARED IMPORTED GLOBAL)
else()
  add_library(netcdff STATIC IMPORTED GLOBAL)
endif()
set(NETCDFF_LIBRARY ${CMAKE_BINARY_DIR}/${CMAKE_INSTALL_LIBDIR}/libnetcdff${LIB_SUFFIX})
set_target_properties(netcdff PROPERTIES IMPORTED_LOCATION ${NETCDFF_LIBRARY})
set(NETCDFF_VERSION 4.6.2)
set(NETCDFF_DOWNLOAD_URL https://github.com/Unidata/netcdf-fortran/archive/refs/tags/v${NETCDFF_VERSION}.zip)
set(NETCDFF_MD5 4e4489f6fddc5674028d6306242dd0bf)
set(NETCDFF_CMAKE_ARGS
  -DCMAKE_INSTALL_PREFIX=${CMAKE_INSTALL_PREFIX}
  -DCMAKE_C_COMPILER=${CMAKE_C_COMPILER}
  -DCMAKE_Fortran_COMPILER=${CMAKE_Fortran_COMPILER}
  -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
  -DCMAKE_LIBRARY_PATH=${CMAKE_BINARY_DIR}/lib
  -DCMAKE_Fortran_COMPILER=${CMAKE_Fortran_COMPILER}
  -DCMAKE_Fortran_FLAGS=${CMAKE_Fortran_FLAGS}
  -DBUILD_SHARED_LIBS=${BUILD_SHARED_LIBS}
  -DNETCDF_C_LIBRARY:FILEPATH=${NETCDF_C_LIBRARY}
  -DNETCDF_C_INCLUDE_DIR:PATH=${CMAKE_BINARY_DIR}/include
  -DBUILD_EXAMPLES=OFF
  -DENABLE_TESTS=OFF
  -DENABLE_FORTRAN_TYPE_CHECKS=OFF
  -DENABLE_FILTER_TESTING=OFF
  -G "${CMAKE_GENERATOR}"
)
# Because netcdf-fortran's CMake installation is broken, we need to set an
# environment variable here (https://github.com/Unidata/netcdf-fortran/issues/278#issuecomment-1939307217)
#set(ENV{LDFLAGS} "-L${CMAKE_BINARY_DIR}/lib -lnetcdf")
ExternalProject_Add(netcdff_proj
  PREFIX ${CMAKE_CURRENT_BINARY_DIR}/netcdf-fortran
  DOWNLOAD_DIR ${CMAKE_SOURCE_DIR}/downloads
  DOWNLOAD_NAME netcdf-fortran.zip
  SOURCE_DIR ${CMAKE_CURRENT_BINARY_DIR}/netcdf-fortran-src
  BINARY_DIR ${CMAKE_CURRENT_BINARY_DIR}/netcdf-fortran-bld
  INSTALL_DIR ${CMAKE_INSTALL_PREFIX}
  URL ${NETCDFF_DOWNLOAD_URL}
  URL_MD5 ${NETCDFF_MD5}
  DEPENDS netcdf
  # we need to replace the CMakeLists.txt file here because the default one is broken
  # (see https://github.com/Unidata/netcdf-fortran/issues/278 for details)
  #PATCH_COMMAND cmake -E copy ${CMAKE_CURRENT_SOURCE_DIR}/netcdf-fortran-CMakeLists.txt ${CMAKE_CURRENT_BINARY_DIR}/netcdf-fortran-src/CMakeLists.txt
  CMAKE_ARGS ${NETCDFF_CMAKE_ARGS}
  LOG_CONFIGURE TRUE
  BUILD_COMMAND ${CMAKE_MAKE_PROGRAM}
  LOG_BUILD TRUE
  INSTALL_COMMAND ${CMAKE_MAKE_PROGRAM} install
  LOG_INSTALL TRUE
  LOG_OUTPUT_ON_FAILURE TRUE
  BUILD_BYPRODUCTS ${NETCDFF_LIBRARY}
)
add_dependencies(netcdff netcdff_proj)
unset(ENV{LDFLAGS})
