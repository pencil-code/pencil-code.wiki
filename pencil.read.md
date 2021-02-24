# pencil.read package

## Submodules

## pencil.read.averages module

Contains the classes and methods to read average files.


### class pencil.read.averages.Averages()
Bases: `object`

Averages – holds Pencil Code averages data and methods.


#### read(plane_list=None, var_index=-1, datadir='data', proc=-1, iter_list=None)
Read Pencil Code average data.

call signature:

read(plane_list=[‘xy’, ‘xz’, ‘yz’], datadir=’data’, proc=-1):

Keyword arguments:

*plane_list*:

    A list of the 2d/1d planes over which the averages were taken.
    Takes ‘xy’, ‘xz’, ‘yz’, ‘y’, ‘z’.

*iter_list*

    list of iteration indices for which to sample the slices

*var_index*:

    Index of variable from among within the ‘y’ or ‘z’ averages.
    Takes an integer value < len(yaver.in or zaver.in).

*datadir*:

    Directory where the data is stored.

*proc*:

    Processor to be read. If -1 read all and assemble to one array.
    Only affects the reading of ‘yaverages.dat’ and ‘zaverages.dat’.


### pencil.read.averages.aver(\*args, \*\*kwargs)
> Read Pencil Code average data.

> call signature:

> read(plane_list=[‘xy’, ‘xz’, ‘yz’], datadir=’data’, proc=-1):

> Keyword arguments:

> *plane_list*:

>     A list of the 2d/1d planes over which the averages were taken.
>     Takes ‘xy’, ‘xz’, ‘yz’, ‘y’, ‘z’.

*iter_list*

    list of iteration indices for which to sample the slices

*var_index*:

    > Index of single variable taken from among the ‘y’ or ‘z’ averages.
    > Takes an integer value < len(yaver.in or zaver.in).

    *datadir*:

        Directory where the data is stored.

    *proc*:

        Processor to be read. If -1 read all and assemble to one array.
        Only affects the reading of ‘yaverages.dat’ and ‘zaverages.dat’.

## pencil.read.dim module

Contains the classes and methods to read the simulation dimensions.


### class pencil.read.dim.Dim()
Bases: `object`

Dim – holds pencil code dimension data.


#### read(datadir='data', proc=-1, ogrid=False, down=False)
Read the dim.dat file.

call signature:

read(self, datadir=’data’, proc=-1)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*proc*

    Processor to be read. If proc is -1, then read the ‘global’
    dimensions. If proc is >=0, then read the dim.dat in the
    corresponding processor directory.


### pencil.read.dim.dim(\*args, \*\*kwargs)
Read the dim.dat file.

call signature:

dim(datadir=’data’, proc=-1)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*proc*

    Processor to be read. If proc is -1, then read the ‘global’
    dimensions. If proc is >=0, then read the dim.dat in the
    corresponding processor directory.

## pencil.read.grid module

Contains classes and methods to read the grid data.


### class pencil.read.grid.Grid()
Bases: `object`

Grid – holds pencil code time grid data.


#### read(datadir='data', proc=-1, quiet=False, trim=False)
Read the grid data from the pencil code simulation.
If proc < 0, then load all data and assemble.
Otherwise, load grid from specified processor.

call signature:

grid(datadir=’data’, proc=-1, quiet=False, trim=False)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*proc*

    Processor to be read. If proc is -1, then read the ‘global’
    grid. If proc is >=0, then read the grid.dat in the
    corresponding processor directory.

*quiet*

    Flag for switching of output.

*trim*

    Cuts off the ghost points.


### pencil.read.grid.grid(\*args, \*\*kwargs)
Read the grid data from the pencil code simulation.
If proc < 0, then load all data and assemble.
Otherwise, load grid from specified processor.

call signature:

grid(datadir=’data’, proc=-1, quiet=False, trim=False)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*proc*

    Processor to be read. If proc is -1, then read the ‘global’
    grid. If proc is >=0, then read the grid.dat in the
    corresponding processor directory.

*quiet*

    Flag for switching of output.

*trim*

    Cuts off the ghost points.

## pencil.read.index module

Contains the index information.


### class pencil.read.index.Index()
Bases: `object`

Index – holds pencil code index data.


#### read(datadir='data', param=None, dim=None)
Read Pencil Code index data from index.pro.

call signature:

read(self, datadir=’data’, param=None, dim=None)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*param*

    Parameter object.

*dim*

    Dimension object.


### pencil.read.index.index(\*args, \*\*kwargs)
Read Pencil Code index data from index.pro.

call signature:

read(datadir=’data’, param=None, dim=None)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*param*

    Parameter object.

*dim*

    Dimension object.

## pencil.read.ogdim module

Contains the classes and methods to read the simulation dimensions.


### class pencil.read.ogdim.ogDim()
Bases: `pencil.read.dim.Dim`

ogDim – holds pencil code dimension data.


### pencil.read.ogdim.ogdim(\*args, \*\*kwargs)
Read the ogdim.dat file.

call signature:

ogdim(datadir=’data’, proc=-1)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*proc*

    Processor to be read. If proc is -1, then read the ‘global’
    dimensions. If proc is >=0, then read the dim.dat in the
    corresponding processor directory.

## pencil.read.ogvar module

Contains the read class for the OGVAR file reading,
some simulation attributes and the data cube.


### class pencil.read.ogvar.ogDataCube()
Bases: `pencil.read.var.DataCube`

DataCube – holds Pencil Code OGVAR file data.


#### transform(trim_all)
Transform velocity coordinates from ur and uth to ux and uy.


### pencil.read.ogvar.ogvar(\*args, \*\*kwargs)
Read OGVAR files from Pencil Code. If proc < 0, then load all data
and assemble, otherwise load OGVAR file from specified processor.

The file format written by output() (and used, e.g. in ogvar.dat)
consists of the followinig Fortran records:
1. data(mx, my, mz, nvar)
2. t(1), x(mx), y(my), z(mz), dx(1), dy(1), dz(1), deltay(1)
Here nvar denotes the number of slots, i.e. 1 for one scalar field, 3
for one vector field, 8 for ogvar.dat in the case of MHD with entropy.
but, deltay(1) is only there if lshear is on! need to know parameters.

call signature:

ogvar(var_file=’’, datadir=’data’, proc=-1, iogvar=-1,

    quiet=True, trimall=False,
    magic=None, sim=None, precision=’f’)


* **Keyword Arguments**

    
    * **var_file** – Name of the OGVAR file.


    * **datadir** – Directory where the data is stored.


    * **proc** – Processor to be read. If -1 read all and assemble to one array.


    * **iogvar** – Index of the OGVAR file, if var_file is not specified.


    * **quiet** – Flag for switching off output.


    * **trimall** – Trim the data cube to exclude ghost zones.


    * **magic** – Values to be computed from the data, e.g. B = curl(A).


    * **sim** – Simulation sim object.


    * **precision** – Precision of the data. Either float ‘f’ or double ‘d’.


## pencil.read.param module

Contains the parameters of the simulation.


### class pencil.read.param.Param()
Bases: `object`

Param – holds the simulation parameters.


#### read(datadir='data', param1=False, param2=False, quiet=True, conflicts_quiet=False, asdict=True, nest_dict=True, append_units=True)
Read Pencil Code simulation parameters.
Requires: nl2python perl script (based on Wolfgang Dobler’s nl2idl script).

call signature:

read(datadir=’data’, param1=False, param2=False, quiet=True,

    conflicts_quiet=False, asdict=True, nest_dict=True,
    append_units=True)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*param1*:

    Selects the set of parameters only from start.

*param2*:

    Selects the set of parameters only from run.

*quiet*

    Flag for switching off output.

*conflicts_quiet*

    Flag for switching off printing duplicate labels.

*asdict*

    Reads parameters as dictionary.

*nest_dict*

    Reads parameters as nested dictionary.

*append_units*

    Derives dimensional units from standard code units.


### pencil.read.param.param(\*args, \*\*kwargs)
Read Pencil Code simulation parameters.
Requires: nl2python perl script (based on Wolfgang Dobler’s nl2idl script).

call signature:

read(datadir=’data’, param1=False, param2=False, quiet=True,

    conflicts_quiet=False, asdict=True, nest_dict=True, append_units=True)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*param1*:

    Selects the set of parameters only from start.

*param2*:

    Selects the set of parameters only from run.

*quiet*

    Flag for switching of output.

*conflicts_quiet*

    Flag for switching off printing duplicate labels.

*asdict*

    Reads parameters as dictionary.

*nest_dict*

    Reads parameters as nested dictionary.

*append_units*

    Derives dimensional units from standard code units.

Return:
Instance of the pencil.read.param.Param class.
All of the selected parameters are imported as class members.

## pencil.read.pdim module

Contains the perticle dimension class and its reading routine.


### class pencil.read.pdim.PDim(npar, mpvar, npar_stalk, mpaux)
Bases: `object`

Class holding the data from pdim.dat and its methods.


#### read(sim=None, datadir='data')
Read the pdim.dat file.

call signature:

read(pdim(sim=None, datadir=’data’)

Keyword arguments:

*sim*:

    Specifies the simulation oject from which to obtain the datadir.

*datadir*:

    Directory where the data is stored.


### pencil.read.pdim.pdim(\*args, \*\*kwargs)
Read the pdim.dat file.

call signature:

read(pdim(sim=None, datadir=’data’)

Keyword arguments:

*sim*:

    Specifies the simulation oject from which to obtain the datadir.

*datadir*:

    Directory where the data is stored.

## pencil.read.pencil_record_types module

## pencil.read.phiaverages module

Contains the classes and methods to read phi-averaged files.


### class pencil.read.phiaverages.Averages()
Bases: `object`

Averages – holds Pencil Code averages data and methods.


#### read(datadir='data', avg_file='1', var_index=-1, iter_list=None)
Read Pencil Code phi-average data.

call signature:

read(avf_file=’1’):

Keyword arguments:

*iter_list*

    list of iteration indices for which to sample the slices

*var_index*:

    Index of variable from among within the ‘y’ or ‘z’ averages.
    Takes an integer value < len(yaver.in or zaver.in).


### pencil.read.phiaverages.phiaver(\*args, \*\*kwargs)
> Read Pencil Code phi-averaged data.

> call signature:

> read(avg_file=’1’):

> Keyword arguments:

*iter_list*

    list of iteration indices for which to sample the slices

*var_index*:

    Index of single variable taken from among the ‘phi’ averages.
    Takes an integer value < len(phiaver.in).

## pencil.read.power module

Contains the classes and methods to read the power spectra.


### class pencil.read.power.Power()
Bases: `object`

Power – holds power spectrum data.


#### read(datadir='data', quiet=False)
Read the power spectra.

call signature:

power(datadir=’data’,quiet=False)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*quiet*

    Flag for switching off output.


### pencil.read.power.power(\*args, \*\*kwargs)
Read the power spectra.

call signature:

power(datadir=’data’, quiet=False)

Keyword arguments:

*datadir*:

    Directory where the data is stored.

*quiet*

    Flag for switching off output.

## pencil.read.pstalk module


### class pencil.read.pstalk.ParticleStalkData(datadir=False, sim=False, tmin=0, tmax=-1, noutmax='-1', swap_endian=False, quiet=False, use_existing_pstalk_sav=False)
Bases: `object`

ParticleStalkData – holds Pencil Code PSTALK file data.


### pencil.read.pstalk.pstalk(\*args, \*\*kwargs)
Read PSTALK files from Pencil Code using IDL.
Uses IDL<->Python Bridge, this must be activated manually!


* **Parameters**

    
    * **datadir      specify datadir****, ****default False** (*-*) – 


    * **sim           specify simulation from which you want to read** (*-*) – 


    * **swap_endian   change if needed to True****, ****default False** (*-*) – 


    * **quiet         verbosity****, ****default False** (*-*) – 


## pencil.read.pvar module


### class pencil.read.pvar.ParticleData(varfile='pvar.dat', npar_max=-1, datadir=False, sim=False, proc=-1, swap_endian=False, quiet=False, DEBUG=False)
Bases: `object`

Read PVAR files from Pencil Code using IDL.
Uses IDL<->Python Bridge, this must be activated manually!

!! WARNING: SHAPE IS AS IN IDL: (X, Y, Z) !!


* **Parameters**

    
    * **datadir      specify datadir****, ****default False** (*-*) – 


    * **sim           specify simulation from which you want to read** (*-*) – 


    * **varfile       put 'PVARXYZ'**** or ****just number here****, ****'VAR' will be replaced by 'PVAR' autom.** (*-*) – 


    * **npar_max      maximal number of particles to be read in** (*-*) – 


    * **proc          read from single proc****, ****set number here** (*-*) – 


    * **swap_endian   change if needed to True****, ****default False** (*-*) – 


    * **quiet         verbosity****, ****default False** (*-*) – 


If needed add manually to this script:

    
    * rmv, irmv, trmv, oldrmv are used for ???


    * solid_object is used for ???


    * theta_arr is used for ???


    * savefile is used for ???


### pencil.read.pvar.pvar(\*args, \*\*kwargs)
Read PVAR files from Pencil Code using IDL. Does also work with block decomposition.
Uses IDL<->Python Bridge, this must be activated manually!

!! WARNING: SHAPE IS AS IN IDL: (X, Y, Z) !!


* **Parameters**

    
    * **varfile       put 'PVARXYZ'**** or ****just number here****, ****'VAR' will be replaced by 'PVAR' autom.** (*-*) – 


    * **npar_max      maximal number of particles to be read in** (*-*) – 


    * **datadir      specify datadir****, ****default False** (*-*) – 


    * **sim           specify simulation from which you want to read** (*-*) – 


    * **proc          read from single proc****, ****set number here** (*-*) – 


    * **swap_endian   change if needed to True****, ****default False** (*-*) – 


    * **quiet         verbosity****, ****default False** (*-*) – 


If needed add manually to this script:

    
    * rmv, irmv, trmv, oldrmv are used for ???


    * solid_object is used for ???


    * theta_arr is used for ???


    * savefile is used for ???

## pencil.read.slices module

Contains the classes and methods to read slice files.


### class pencil.read.slices.SliceSeries()
Bases: `object`

SliceSeries – holds Pencil Code slices data and methods.


#### read(field='', extension='', datadir='data', proc=-1, old_file=False, precision='f', iter_list=None, vlarge=1000000000, quiet=True)
Read Pencil Code slice data.

call signature:

read(field=’’, extension=’’, datadir=’data’, proc=-1,

    old_file=False, precision=’f’, quiet=True)

Keyword arguments:

*field*:

    Name of the field(s) to be read.

*extension*

    Specifies the slice(s).

*datadir*:

    Directory where the data is stored.

*proc*:

    Processor to be read. If -1 read all and assemble to one array.

*old_file*

    Flag for reading old file format.

*precision*:

    Precision of the data. Either float ‘f’ or double ‘d’.

*iter_list*

    list of iteration indices for which to sample the slices

*vlarge*

    size of arrays over which memory limits reshaping

*quiet*:

    Print progress


### pencil.read.slices.slices(\*args, \*\*kwargs)
> Read Pencil Code slice data.

> call signature:

> read(field=’’, extension=’’, datadir=’data’, proc=-1,

>     old_file=False, precision=’f’, iter_list=None, quiet=True)

> Keyword arguments:

> *field*:

>     Name of the field(s) to be read.

> *extension*

>     Specifies the slice(s).

> *datadir*:

>     Directory where the data is stored.

> *proc*:

>     Processor to be read. If -1 read all and assemble to one array.

> *old_file*

>     Flag for reading old file format.

> *precision*:

>     Precision of the data. Either float ‘f’ or double ‘d’.

*iter_list*

    list of iteration indices for which to sample the slices

*vlarge*

    > size of arrays over which memory limits reshaping

    *quiet*:

        Print progress if False

## pencil.read.ts module

Contains the classes and methods to read the time series file.


### class pencil.read.ts.TimeSeries()
Bases: `object`

TimeSeries – holds Pencil Code time series data.


#### read(file_name='time_series.dat', datadir='data', quiet=False, comment_char='#', sim=None, unique_clean=False)
Read Pencil Code time series data.

call signature:

read(file_name=’time_series.dat’, datadir=’data’,

    quiet=False, comment_char=’#’, sim=None, unique_clean=False)

Keyword arguments:

*file_name*:

    Name of the time series file.

*datadir*:

    Directory where the data is stored.

*quiet*

    Flag for switching of output.

*comment_char*

    Comment character in the time series file.

*sim*

    Simulation object from which to take the datadir.

*unique_clean*

    Set True, np.unique is used to clean up the ts, e.g. remove errors
    at the end of crashed runs.


### pencil.read.ts.ts(\*args, \*\*kwargs)
Read Pencil Code time series data.

call signature:

ts(file_name=’time_series.dat’, datadir=’data’,

    quiet=False, comment_char=’#’, sim=None, unique_clean=False)

Keyword arguments:

*file_name*:

    Name of the time series file.

*datadir*:

    Directory where the data is stored.

*quiet*

    Flag for switching off output.

*comment_char*

    Comment character in the time series file.

*sim*

    Simulation object from which to take the datadir.

*unique_clean*

    Set True, np.unique is used to clean up the ts, e.g. remove errors
    at the end of crashed runs.

## pencil.read.var module

Contains the read class for the VAR file reading,
some simulation attributes and the data cube.


### class pencil.read.var.DataCube()
Bases: `object`

DataCube – holds Pencil Code VAR file data.


#### magic_attributes(param)
Compute some additional ‘magic’ quantities.


#### read(var_file='', datadir='data', proc=-1, ivar=-1, quiet=True, trimall=False, magic=None, sim=None, precision='d', lpersist=False)
Read VAR files from Pencil Code. If proc < 0, then load all data
and assemble, otherwise load VAR file from specified processor.

The file format written by output() (and used, e.g. in var.dat)
consists of the followinig Fortran records:
1. data(mx, my, mz, nvar)
2. t(1), x(mx), y(my), z(mz), dx(1), dy(1), dz(1), deltay(1)
Here nvar denotes the number of slots, i.e. 1 for one scalar field, 3
for one vector field, 8 for var.dat in the case of MHD with entropy.
but, deltay(1) is only there if lshear is on! need to know parameters.

call signature:

var(var_file=’’, datadir=’data’, proc=-1, ivar=-1, quiet=True,

    trimall=False, magic=None, sim=None, precision=’d’)


* **Keyword Arguments**

    
    * **var_file** – Name of the VAR file.


    * **datadir** – Directory where the data is stored.


    * **proc** – Processor to be read. If -1 read all and assemble to one array.


    * **ivar** – Index of the VAR file, if var_file is not specified.


    * **quiet** – Flag for switching off output.


    * **trimall** – Trim the data cube to exclude ghost zones.


    * **magic** – Values to be computed from the data, e.g. B = curl(A).


    * **sim** – Simulation sim object.


    * **precision** – Float (f) or double (d).



### pencil.read.var.var(\*args, \*\*kwargs)
Read VAR files from Pencil Code. If proc < 0, then load all data
and assemble, otherwise load VAR file from specified processor.

The file format written by output() (and used, e.g. in var.dat)
consists of the followinig Fortran records:
1. data(mx, my, mz, nvar)
2. t(1), x(mx), y(my), z(mz), dx(1), dy(1), dz(1), deltay(1)
Here nvar denotes the number of slots, i.e. 1 for one scalar field, 3
for one vector field, 8 for var.dat in the case of MHD with entropy.
but, deltay(1) is only there if lshear is on! need to know parameters.

call signature:

var(var_file=’’, datadir=’data’, proc=-1, ivar=-1, quiet=True,

    trimall=False, magic=None, sim=None, precision=’f’)


* **Keyword Arguments**

    
    * **var_file** – Name of the VAR file.


    * **datadir** – Directory where the data is stored.


    * **proc** – Processor to be read. If -1 read all and assemble to one array.


    * **ivar** – Index of the VAR file, if var_file is not specified.


    * **quiet** – Flag for switching off output.


    * **trimall** – Trim the data cube to exclude ghost zones.


    * **magic** – Values to be computed from the data, e.g. B = curl(A).


    * **sim** – Simulation sim object.


    * **precision** – Float (f) or double (d).


    * **lpersist** – Read the persistent variables if they exist


The default var file is var.dat (which is the latests snapshot of the fields)

Return:
Instance of the pencil.read.var.DataCube class.
All of the computed fields are imported as class members.

## pencil.read.zprof module

Contains the classes and methods to read the time series file.


### class pencil.read.zprof.ZProfile()
Bases: `object`

ZProfile – holds the zprofile data.


#### read(var_name, datadir='data', dim=None, nfield=1)
Read vertical profiles written in data/proc\*/zprof_varname.dat.
Returns a ZProfile object with z and profiles(z).

call signature:

zprof(var_name, datadir=’data’, dim=None, nfield=1):

Keyword arguments:

*var_name*:

    Name of the zprof var file.

*datadir*:

    Directory where the data is stored.

*dim*

    Dimension object.

*nfield*

    Number of fields to be read.


### pencil.read.zprof.zprof(\*args, \*\*kwargs)
Read vertical profiles written in data/proc\*/zprof_varname.dat.
Returns a ZProfile object with z and profiles(z).

call signature:

zprof(var_name, datadir=’data’, dim=None, nfield=1):

Keyword arguments:

*var_name*:

    Name of the zprof var file.

*datadir*:

    Directory where the data is stored.

*dim*

    Dimension object.

*nfield*

    Number of fields to be read.

## Module contents

Reading routines for the pencil code data.
