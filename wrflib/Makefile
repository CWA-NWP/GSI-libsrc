CP      = /bin/cp -p
RM      = /bin/rm -f
MKDIR   = /bin/mkdir -p
AR      = ar cr

MAKE_CONF = Makefile.conf
include $(MAKE_CONF)

#------------

OBJS    = pack_utils.o io_int_stubs.o wrf_io.o module_driver_constants.o module_machine.o field_routines.o

LIBS    = libwrfio_nf.a libwrfio_int.a

#------------

all: $(OBJS) library

library: $(LIBS)

libwrfio_nf.a: wrf_io.o field_routines.o
	$(AR) libwrfio_nf.a wrf_io.o field_routines.o

libwrfio_int.a: io_int_stubs.o
	$(AR) libwrfio_int.a io_int_stubs.o

wrf_io.o: wrf_io.f90
	$(FC) $(FFLAGS) -c $< -I$(NETCDF_INC)

field_routines.o: field_routines.F90 wrf_io.o
	$(FC) $(FFLAGS) -c $< -I$(NETCDF_INC)

io_int_stubs.o: io_int_stubs.f90
	$(FC) $(FFLAGS) -c $<

module_driver_constants.o: module_driver_constants.F90
	$(FC) $(FFLAGS) -c $<

module_machine.o: module_machine.F90 module_driver_constants.o
	$(FC) $(FFLAGS) -c $<

pack_utils.o: pack_utils.c
	$(CC) $(CFLAGS) -c $<

clean:
	$(RM) *.o *.mod *.MOD *.lst *.a
