cmake_minimum_required(VERSION 2.8)
if(BUILD_NCDIAG)
  set(CMAKE_Fortran_MODULE_DIRECTORY ${NCDIAG_INCS})

  # NetCDF-4 library
# include(./cmake/FindBaselibs.cmake)
  include_directories( ${NETCDF_INCLUDES} ${NCDIAG_INCS} )

  # 32-bit reals, for now
  add_definitions(-D_REAL4_)
# add_definitions(-D_REAL8_)
  FILE(GLOB ALLNCDIAG_SRC ${CMAKE_CURRENT_SOURCE_DIR}/*90 )
  FILE(GLOB NCDIAG_SRC ${CMAKE_CURRENT_SOURCE_DIR}/*90 )
  LIST(REMOVE_ITEM NCDIAG_SRC ${CMAKE_CURRENT_SOURCE_DIR}/kinds.F90 ) 
  set(KINDS_SRC ${CMAKE_CURRENT_SOURCE_DIR}/kinds.F90 ) 
# set_source_files_properties( ${NCDIAG_SRC} PROPERTIES CMAKE_Fortran_MODULE_DIRECTORY ${PROJECT_BINARY_DIR}/include )
# set_source_files_properties( ${KIND_SRC} PROPERTIES CMAKE_Fortran_MODULE_DIRECTORY ${PROJECT_BINARY_DIR}/libsrc/include )
  add_library(ncdiag STATIC ${ALLNCDIAG_SRC})

endif(BUILD_NCDIAG)

