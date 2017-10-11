set(this nc_diag_read)
project(${this} Fortran)

cmake_minimum_required(VERSION 2.8)

set(
  this_src
  kinds.F90
  nc_diag_read_mod.F90
  ncdr_alloc_assert.f90
  ncdr_attrs.f90
  ncdr_attrs_fetch.f90
  ncdr_check.f90
  ncdr_climsg.F90
  ncdr_dims.f90
  ncdr_global_attrs.f90
  ncdr_global_attrs_fetch.f90
  ncdr_realloc_mod.F90
  ncdr_state.f90
  ncdr_types.f90
  ncdr_vars.f90
  ncdr_vars_fetch.f90
  netcdf_unlimdims.F90
  )

add_library(${this} STATIC ${this_src})
