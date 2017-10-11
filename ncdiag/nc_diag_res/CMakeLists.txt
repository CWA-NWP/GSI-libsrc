set(this nc_diag_res)
project(${this} Fortran)

cmake_minimum_required(VERSION 2.8)

set(
  this_src
  nc_diag_res.f90
  ncdres_climsg.F90
  nc_diag_fson/src/nc_diag_fson.f90
  nc_diag_fson/src/ncdf_value_m.f90
  nc_diag_fson/src/ncdf_string_m.f90
  nc_diag_fson/src/ncdf_path_m.f90
  )

add_library(${this} STATIC ${this_src})
