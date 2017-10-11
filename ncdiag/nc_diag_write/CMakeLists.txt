set(this nc_diag_write)
project(${this} Fortran)

cmake_minimum_required(VERSION 2.8)
if(BUILD_UTIL)
  file(GLOB LOCAL_SRC ${CMAKE_CURRENT_SOURCE_DIR}/*.f90)
  set_source_files_properties( ${LOCAL_SRC} PROPERTIES COMPILE_FLAGS ${UTIL_Fortran_FLAGS} )
  add_executable(gribmean.x  ${LOCAL_SRC} )
  set_target_properties( gribmean.x PROPERTIES COMPILE_FLAGS ${UTIL_Fortran_FLAGS} )
  SET( CMAKE_EXE_LINKER_FLAGS  "${CMAKE_EXE_LINKER_FLAGS} ${OMPFLAG}" )
  include_directories( ${CORE_INCS} ) 
  target_link_libraries( gribmean.x ${CORE_LIBRARIES} ${MPI_Fortran_LIBRARIES} )
  add_dependencies( gribmean.x enkflib enkfdeplib )
endif()


set(
  this_src
  kinds.F90
  nc_diag_write_mod.F90
  ncdw_chaninfo.F90
  ncdw_ciresize.F90
  ncdw_climsg.F90
  ncdw_data2d.F90
  ncdw_dresize.F90
  ncdw_lheader.F90
  ncdw_metadata.F90
  ncdw_mresize.F90
  ncdw_realloc.F90
  ncdw_state.f90
  ncdw_strarrutils.F90
  ncdw_types.F90
  ncdw_varattr.F90
  )
add_library(nc_diag_write STATIC ${this_src})
