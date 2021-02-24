# pencil.calc package

## Submodules

## pencil.calc.Reynolds module

Calculate the Reynolds number fields from the momentum and induction
equations using the ratio of advective to diffusive expressions.


### pencil.calc.Reynolds.fluid_reynolds(uu, param, grid, lnrho=[], shock=[], nghost=3, lmix=True, quiet=True)
Computes the fluid Reynolds number from the advective and effective
viscous expressions in the momentum equation.

call signature:

fluid_reynolds(uu, ivisc, grid, rho=None, shock=None, nghost=3)


* **Keyword Arguments**

    
    * **\*uu\*** – The velocity field [3,mz,my,mx] from the simulation data


    * **\*param\*** – The Param simulation object with viscosity data information


    * **\*grid\*** – The Grid simulation object


    * **\*lnrho\*** – The log density field if it is non-uniform


    * **\*shock\*** – The shock variable if shock viscosity is applied


    * **\*nghost\*** – The number of ghost zones appropriate to the order of accuracy


    * **\*lmix\*** – Option not to include hyper values when Laplacian values present



### pencil.calc.Reynolds.magnetic_reynolds(uu, param, grid, aa=[], bb=[], jj=[], nghost=3, lmix=True, quiet=True)
Computes the magnetic Reynolds number from the advective and effective
resistive expressions in the induction equation.

call signature:

magnetic_reynolds(uu, param, grid, aa=None, bb=None, jj=None, nghost=3):


* **Keyword Arguments**

    
    * **\*uu\*** – The velocity field [3,mz,my,mx] from the simulation data


    * **\*param\*** – The Param simulation object with resistivity data information


    * **\*grid\*** – The Grid simulation object


    * **\*aa\*** – The vector potential if bb is not present or hyper diffusion


    * **\*bb\*** – The magnetic field


    * **\*jj\*** – The current density field


    * **\*nghost\*** – The number of ghost zones appropriate to the order of accuracy


    * **\*lmix\*** – Option not to include hyper values when Laplacian values present


## pencil.calc.accuracy module


### pencil.calc.accuracy.maxerror(u1, u2)
Find the larges error between values from u1 and u2 (for the
same indices).


### pencil.calc.accuracy.order_accuracy(simulations=[], nstrips=0, twonorm_arr=[], field='ux', var_file='ogvar.dat', direction='x')
Compute an estimate of the order of accuracy, using two-norms where
the finest grid is used as reference solution u_0.
Return array of orders of accuracy, where each order p is for computation along one strip.

p = log(||u(Delta x) - u_0|| / ||u(Delta x/2) - u_0||)/log(2)

Keyword arguments:

*simulations*

    array of simulation names to be included in the computations

*nstrips*

    number of strips to include in twonorm_array
    twonorm is computed along each strip, and the strips must coencide on the each
    grid used in such a grid refinement study

*twonorm_arr*

    array of computed two-normes, if these are available
    if empty, routine will compute these

*field*

    variable used in accuracy assessment

*varfile*:

    name of varfile to read from each sim

*direction*:

    compute two-norm along ‘x’ or ‘y’ direction


### pencil.calc.accuracy.twonorm(u1, u2, dx)
Compute the two-norm error of two spatial vectors u1 and u2.
The distance between grid points used in calculation is dx.


### pencil.calc.accuracy.twonorm_accuracy(simulations, field='ux', strip=0, var_file='ogvar.dat', direction='x', noerr=True, quiet=True)
Assessment of accuracy of simulation:
Computes the two-norm error of all available simulation, where the simulation
with the maximum amount of grid points is used as the correct/reference solution.
E.g., for runs with grid points assessment of accuracy of x-component of velocity
along the y-direction, for runs with grid points nxgrid = n, 2n, 4n, 8n, compute

|| u_n - u_0 || = dy sumlimits_{n=0}^n (sqrt(u_n(x_n)-u_0(x_8n)))

for all runs (except for the 8n case, used as reference).

Requires that the runs have matching grids, that is, grid refined by a factor of 2m,
and grids adjusted so that the grid point overlap (needs ofset if periodic BC is used).

call signature:

    twonorm_accuracy(simulations)

Keyword arguments:

*simulations*

    array of simulation names to be included in the computations

*field*

    variable used in accuracy assessment

*strip*:

    index for strip along coordinate

*var_file*:

    name of varfile to read from each sim

*direction*:

    compute two-norm along ‘x’ or ‘y’ direction

*noerr*:

    set to false if you want to return an array of maximum error along strip, in
    addition to the two-norm

Returns

    array of two-norms where the larges array is used as base


### pencil.calc.accuracy.twonorm_accuracy1D(simulations, field='ur', strip=1, direction='r', varfile='ogvar.dat', noerr=True, quiet=True)
Assessment of accuracy of simulation:
Computes the two-norm error of all available simulation, where the simulation
with the maximum amount of grid points is used as the correct/reference solution.
E.g., for runs with grid points assessment of accuracy of x-component of velocity
along the y-direction, for runs with grid points nxgrid = n, 2n, 4n, 8n, compute

|| u_n - u_0 || = dy sumlimits_{n=0}^n (sqrt(u_n(x_n)-u_0(x_8n)))

for all runs (except for the 8n case, used as reference).

Requires that the runs have matching grids, that is, grid refined by a factor of 2m,
and grids adjusted so that the grid point overlap (needs ofset if periodic BC is used).

call signature:

    twonorm_accuracy(simulations)

Keyword arguments:

*simulations*

    array of simulation names to be included in the computations

*field*

    variable used in accuracy assessment

*varfile*:

    name of varfile to read from each sim

*noerr*:

    set to false if you want to return an array of maximum error along strip, in
    addition to the two-norm

Returns

    array of two-norms where the larges array is used as base


### pencil.calc.accuracy.twonorm_accuracy2D(simulations, field='ur', var_file='ogvar.dat', noerr=True, quiet=True)
Assessment of accuracy of simulation:
Computes the two-norm error of all available simulation, where the simulation
with the maximum amount of grid points is used as the correct/reference solution.
E.g., for runs with grid points assessment of accuracy of x-component of velocity
along the y-direction, for runs with grid points nxgrid = n, 2n, 4n, 8n, compute

|| u_n - u_0 || = dy sumlimits_{n=0}^n (sqrt(u_n(x_n)-u_0(x_8n)))

for all runs (except for the 8n case, used as reference).

Requires that the runs have matching grids, that is, grid refined by a factor of 2m,
and grids adjusted so that the grid point overlap (needs ofset if periodic BC is used).

call signature:

    twonorm_accuracy(simulations)

Keyword arguments:

*simulations*

    array of simulation names to be included in the computations

*field*

    variable used in accuracy assessment

*varfile*:

    name of varfile to read from each sim

*noerr*:

    set to false if you want to return an array of maximum error along strip, in
    addition to the two-norm

Returns

    array of two-norms where the larges array is used as base


### pencil.calc.accuracy.twonorm_array(simulations, nstrips, field='ux', var_file='ogvar.dat', direction='x')
Compute twonorm_accuracy along the selected direction, for a number of ‘strips’.
See twonorm_accuracy for details.

call signature:

    twonorm_array(simulations,nstrips)

Keyword arguments:

*simulations*

    array of simulation names to be included in the computations

*nstrips*

    number of strips to include in twonorm_array
    twonorm is computed along each strip, and the strips must coencide on the each
    grid used in such a grid refinement study

*field*

    variable used in accuracy assessment

*varfile*:

    name of varfile to read from each sim

*direction*:

    compute two-norm along ‘x’ or ‘y’ direction

## pencil.calc.aver2h5 module


### pencil.calc.aver2h5.zav2h5(folder='.', dataset='', filename='emftensors.h5', timereducer='mean', hdf5dir='data/', l_correction=True, t_correction=8972.0, rmfzeros=4, rmbzeros=2, dgroup='emftensor')
If large dataset MPI may be required.
Loads Averages object and applies tensors calculation and reforms for
efficient writing to hdf5 for mean field module simulations.
MPI call needs to be improved to avoid MemoryError for large files
with read.aver(plane_list=[‘z’])
timereducers needs to be expanded to include various smoothing options

## pencil.calc.draglift module

Contains classes and methods to compute drag, lift and Strouhal number
for a cylinder in a cross flow


### class pencil.calc.draglift.Draglift()
Bases: `object`

Grid – holds pencil code time grid data.


#### compute(simulation, d_cylinder=0.1, u_0=1.0, flow_dir='y', t_start=-1)
Compute the drag coefficienc, rms drag, lift coefficient, rms lift and Strouhal number of a given time series
Requires time series T as input, on the form given in the pencil code where T.t, T.c_dragx and T.c_dragy are avaliable quantities
Cylinder diameter, fluid mean velocity , flow direction and start time of drag computations velocity should also be given as input.


#### set_name(simulation)

### pencil.calc.draglift.draglift(simulations, sortby='dx', \*\*kwargs)
Compute mean drag coefficient, rms lift coefficient, and Strouhal number
for flow past a circular cylinder.
If the flow is steady, only drag and lift coefficients are computed.

Call signature:

    draglift(simulations, d_cylinder=0.1, u_0=1.0, flow_dir=’y’,

        t_start=-1, sortby=’dx’):

Keyword arguments:

*simulations*

    array of simulation names to be included in the computations

*d_cylinder*:

    diameter of the cylinder

*u_0*

    velocity at the inlet

*flow_dir*:

    direction of the flow

*t_start*

    time to start the drag computations from
    should be where the a steady vortex shedding has developed

*sortby*

    property to sort the arrays by
    typical choices for parametric studies are grid size, length of domain, etc.

Returns

    object with information: sim-name, drag (mean), lift (rms), and st (non-dim shedding frequency)


### pencil.calc.draglift.find_extrema(series, maxmin)
Input: Data series, extrama of intereset (max or min)
Use scipy to find this
scipy.signal.argrelextrema(array type of np,comparison operator eg np.greater or np.less)

## pencil.calc.fill_gaps_in_grid module


### pencil.calc.fill_gaps_in_grid.fill_gaps_in_grid(array, key='nan', steps=['interpolate', 'extrapolate'], order=1, DEBUG=False)
Interpolates nans by nearest neighbor method to fill gaps in arrays.
Beware this method does not invoke bondaries correctly!
This method does not work with array beeing a vector field! Hence, use componentwise
and stitch together manually!


* **Parameters**

    
    * **array** (*-*) – array with nans inside


    * **key** (*-*) – indicates array entries that will be interpolated


    * **method** (*-*) – as specified in scipy.interpolate.griddata,
    i.e. use ‘linear’ for 3D data



* **Returns**

    array without nans inside.


### Example

[[0,  1,  0],                 [[0, 1, 0,],

    [1, nan, 1],   -interpol->    [1, 2, 1],
    [0,  1,  0]]                  [0, 1, 0]]

## pencil.calc.part_to_grid module


### pencil.calc.part_to_grid.part_to_grid(xp, yp, zp=False, quantity=False, Nbins=[1024, 1024, 1024], sim=False, extent=False, fill_gaps=False)
Bins quantity based on position data xp and yp to 1024^2 bins like a histrogram.
This method is not using TSC.


* **Parameters**

    
    * **xp****, ****yp** (*-*) – array of x and y positions


    * **zp** (*-*) – specify if 3D run, set False to have zp == 0


    * **quantity** (*-*) – array of same shape as xp and yp, but with quantity to bin, set it False to count number of occurrences/histrogram2d


    * **Nbins** (*-*) – number of histrogram bins for each direction. if 2d only the first two entries in Nbins are used


    * **sim** (*-*) – to extract extent from by loading ghostzone-free grid


    * **extent** (*-*) – [[xmin, xmax],[ymin, ymax]] or set false and instead give a sim
    set extent manually e.g. if you want to include ghost zones


    * **fill_gaps     interpolate empty grid cells** (*-*) – 


Returns: arr, xgrid, ygrid

    
    * arr:          2d array with binned values


    * x-/ygrid:     linspace of used x/y grid


    * zgrid:        if zp != False

### Example

vpx = part_to_grid_2d(pvar.xp, pvar.yp, pvar.vpx), notice that this will execute pc.get_sim() internally to get the extent

## pencil.calc.streamlines module

Traces streamlines of a vector field from z0 to z1, similar to
‘streamlines.f90’.


### class pencil.calc.streamlines.Stream(field, params, xx=(0, 0, 0), time=(0, 1), metric=None, splines=None)
Bases: `object`

Contains the methods and results for the streamline tracing for a field on a grid.


#### trilinear_func(xx, field_x, field_y, field_z, params)
Trilinear spline interpolation like eqtools.trispline.Spline
but return 0 if the point lies outside the box.

call signature:

trilinear_func(xx, field_x, field_y, field_z, params)

Keyword arguments:

*xx*:

    The zyx coordinates of the point to interpolate the data.

*field_xyz*:

    The Spline objects for the velocity fields.

*params*:

    Parameter object.

## pencil.calc.tensors module


### class pencil.calc.tensors.Tensors()
Bases: `object`

Tensors – Holds the calculated z-averaged tensors and code
coefficients


#### calc(aver=[], datatopdir='.', lskip_zeros=False, proc=0, rank=0, rmfzeros=1, rmbzeros=1, iy=None, l_correction=False, t_correction=0.0, dim=None, timereducer=None, trargs=[], tindex=(0, None), imask=None)
object returns time dependent meridional tensors
from Averages object aver.z. u, acoef and bcoef and aver.t

For long DNS runs the ‘zaverages.dat’ file can be very large
so MPI may be required and the data is loaded by processor
as default.

lskip_zeros=True identifies the resetting of the testfield
and rmbzeros and rmfzeros number to exclude before and following
By default none are removed.

iy is the index array that is computed in this MPI process, which
may be a subset of the array on this processor

l_correction=True permits the pencil coefficients computed
prior to the Pencil Code correction implemented after
time=t_correction to be rescaled accordingly to match the new
formulation.

trargs contain optional arguments for the time treatments: mean,
smoothing, etc.

tindex is set to limit the range of the iterations loaded from
Averages in zaverages.dat

The index imask, excluding the resets, can be specified to
ensure all processes use the same mask


### pencil.calc.tensors.tensors_sph(\*args, \*\*kwargs)
## Module contents
