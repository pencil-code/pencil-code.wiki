# pencil.math package

## Subpackages


* pencil.math.derivatives package


    * Submodules


    * pencil.math.derivatives.der module


    * pencil.math.derivatives.der_4th_order_w_ghosts module


    * pencil.math.derivatives.der_6th_order_w_ghosts module


    * pencil.math.derivatives.div_grad_curl module


    * pencil.math.derivatives.simple_centered module


    * Module contents


## Submodules

## pencil.math.Helmholtz module

Perform a Helmholtz decomposition on a vector field returning a pair of
orthogonal vectors with zero divergence and zero curl respectively.


### pencil.math.Helmholtz.helmholtz_fft(tot_field, grid, params, nghost=3, pot=True, rot=True, lno_mean=False, nonperi_bc=None, field_scalar=[], s=None, quiet=True)
Creates the decomposition vector pair for the supplied vector field.

call signature:

helmholz_fft(field, grid, params, )


* **Keyword Arguments**

    
    * **\*tot_field\*** – Vector field of dimension [3,mz,my,mx], which is decomposed.


    * **\*grid\*** – Grid object with grid spacing dx, dy, dz.


    * **\*params\*** – Simulation Params object with domain dimensions Lx, Ly and Lz.


    * **\*nghost\*** – Number of ghost zones to exclude from the fft.


    * **\*lno_mean\*** – Exclude any mean flow from the decomposition - should drop anyway.


    * **\*nonperi_bc** – String if not None with boundary condition label.
    How to apply the bc needs to be implemented as required.


    * **\*field_scalar** – Scalar field (density) as debug tool for energy comparison.


    * **\*s\*** – List of three integers if not None for fft dimension.
    If none the dimension of the field [nz,ny,nx] is used.


## pencil.math.general module

Contains the definitions various short mathematicl function.


### pencil.math.general.is_float(num_str)
Checks if string num_str is a float.

call signature:

is_float(num_str):

Keyword arguments:

*num_str*:

    String containing the number to be checked.


### pencil.math.general.is_int(num_str)
Checks if string num_str is an int.

call signature:

is_int(num_str):

Keyword arguments:

*num_str*:

    String containing the number to be checked.


### pencil.math.general.is_iterable(i)
Checks if i is an iterable.

call signature:

is_iterable(i):

Keyword arguments:

*i*:

    Object to be checked.


### pencil.math.general.is_number(num_str)
Checks if string s is a number.

call signature:

is_number(num_str):

Keyword arguments:

*num_str*:

    String containing the number to be checked.


### pencil.math.general.log_range(a, b, include_ab=False, finer_factor=1)
Returns a log-space from a to b.

    Example: log_range(4, 40) = [4, 5, 6, 7, 8, 9, 10, 20, 30, 40].

call signature:

log_range(a, b, include_ab=False, finer_factor=1):

Keyword arguments:

*a, b*:

    Start and end values.

*include_ab*:

    Always include a and b in the interval.

*finer_factor*:

    Factor by which the range is being refined.


### pencil.math.general.natural_sort(string_list, reverse=False)
Sort a list of float numbers in strings in a natural way.

call signature:

natural_sort(string_list, reverse=False):

Keyword arguments:

*string_list*:

    List of strings. Will be converted to float, then sorted.

*reverse*:

    If true, list in reverse order.


### pencil.math.general.round_next_magnitude(num)
Rounds a number up to the next multiple of 10, e.g. 4.56 will be rounded to 10.

call signature:

round_next_magnitude(num):

Keyword arguments:

*num*:

    Number to be rounded.

## pencil.math.integration module

Contains methods for integrating quantities in different coordinate systems.


### pencil.math.integration.integrate(quantity, dx=1.0, dy=1.0, dz=1.0, x=None, y=None, z=None, coordinate_system='cartesian', axis=(0, 1, 2))
Integrate a field along axis ‘axis’ using the trapezoidal rule.
Works for Cartesian, cylindrical and spherical coordinates.
Works with non-uniform grids.

call signature:

integrate(quantity, dx=1.0, dy=1.0, dz=1.0, x=None, y=None, z=None,

    coordinate_system=’cartesian’, axis=[0, 1, 2]):

Keyword arguments:

*quantity*:

    Quantity to be integrated over of shape [nz, ny, nx].

*dx, dy, dz*:

    Grid spacing in the three dimensions. Not needed when x, y, z
    are specified.

*x, y, z*:

    Radial (x), polar (y) and vertical (z) coordinates, 1d arrays.
    These override dx, dy and dz.
    Can be non-uniform grids.

*coordinate_system*:

    Coordinate system under which to take the divergence.
    Takes ‘cartesian’, ‘cylindrical’ and ‘spherical’.

*axis*:

    Axis along which to integrate.

## pencil.math.interpolation module

Interpolation routines for scalar and vector fields.


### pencil.math.interpolation.vec_int(xyz, field, dxyz, oxyz, nxyz, interpolation='trilinear')
Interpolates the field around position xyz.

call signature:

> vec_int(xyz, field, dxyz, oxyz, nxyz, interpolation=’trilinear’)

Keyword arguments:

*xyz*:

    Position vector around which will be interpolated.

*field*:

    Vector field to be interpolated with shape [nz, ny, nx].

*dxyz*:

    Array with the three deltas.

*oxyz*:

    Array with the position of the origin.

*nxyz*:

    Number of grid points in each direction.

*interpolation*:

    Interpolation method. Can be ‘mean’ or ‘trilinear’.

## pencil.math.primes module

Find the prime factorization of the simulation grid, useful for checking
permissible remesh parameters, parallelization options and fft compatibility.


### pencil.math.primes.common_factors(nx, ny, nz, nmin=8)

### pencil.math.primes.cpu_optimal(nx, ny, nz, mvar=8, maux=0, par={}, nmin=32, MBmin=5.0, minghosts=7, quiet=True, size=1)

### pencil.math.primes.divisors(factors, nmax, nmin=8)

### pencil.math.primes.prime_factors(n)
## pencil.math.structure_function module


### pencil.math.structure_function.structure_function(arr, y, x)

### pencil.math.structure_function.structure_function_shift_range(arr, nmin, nmax, x)
## pencil.math.transform module

Routines to transform coordinates and fields.


### pencil.math.transform.pospolar2cart(r, th)
Transform from polar to cartesian coordinates


### pencil.math.transform.velpolar2cart(vr, vth, r, th, zcoord=0)
Transform from polar velocities to cartesian velocities

call signature:

velpolar2cart(vr, vth, r, th, zcoord=0)

Keyword arguments:

*vr*:

    3D array of velocities in radial direction

*vth*:

    3D array of velocities in theta direction

*r*

    coordinates in radial direction

*th*

    coordinates in theta direction

*zcoord*

    plane in z-dir

## pencil.math.vector_multiplication module

Contains the methods for the dot products and cross product.


### pencil.math.vector_multiplication.cross(a, b)
Take cross of two pencil-code vectors a and b.

call signature:

cross(a, b):

Keyword arguments:

*a*, *b*:

    Pencil-code vectors with shape [3, mz, my, mx].


### pencil.math.vector_multiplication.dot(a, b)
Take dot product of two pencil-code vectors a and b.

call signature:

dot(a, b):

Keyword arguments:

*a*, *b*:

    Pencil-code vectors with shape [3, mz, my, mx].


### pencil.math.vector_multiplication.dot2(a)
Take dot product of a pencil-code vector with itself.

call signature:

dot2(a):

Keyword arguments:

*a*:

    Pencil-code vector with shape [3, mz, my, mx].

## Module contents

Basic mathematical operators, including derivatives.
