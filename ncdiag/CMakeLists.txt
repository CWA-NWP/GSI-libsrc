set(this ncdiag)
project(${this} Fortran)

cmake_minimum_required(VERSION 2.8)
if(BUILD_NCDIAG)
  set(CMAKE_Fortran_MODULE_DIRECTORY "${PROJECT_BINARY_DIR}/include")
#  set(NCDIAG_INC ${CMAKE_Fortran_MODULE_DIRECTORY})

  # NetCDF-4 library
# include(./cmake/FindBaselibs.cmake)
  include_directories(${NETCDF_INCLUDES})

  # 32-bit reals, for now
  add_definitions(-D_REAL4_)

  # sub-projects
  add_subdirectory(nc_diag_read)
  add_subdirectory(nc_diag_write)
  add_subdirectory(nc_diag_res)
  add_subdirectory(nc_diag_cat)
endif(BUILD_NCDIAG)
