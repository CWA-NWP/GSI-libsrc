set(this nc_diag_cat)
project(${this} Fortran)

cmake_minimum_required(VERSION 2.8)

set(
  this_src
  gen_diff_size_netcdf.f90
  kinds.F90
  ncdc_climsg.F90
  ncdc_cli_process.F90
  ncdc_data.F90
  ncdc_dims.F90
  ncdc_metadata.F90
  ncdc_realloc.F90
  ncdc_state.F90
  ncdc_types.f90
  ncdc_vars.F90
  netcdf_unlimdims.F90
  )

# nc_diag_cat depends on nc_diag_write
include_directories("${CMAKE_BINARY_DIR}/nc_diag_write")
add_library(${this} STATIC ${this_src})
add_dependencies(${this} nc_diag_write)
