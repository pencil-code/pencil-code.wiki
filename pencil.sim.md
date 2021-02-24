# pencil.sim package

## Submodules

## pencil.sim.get module


### pencil.sim.get.get(path='.', quiet=False)
Return simulation object from ‘path, if already existing, or creates new
simulation object from path, if its as simulation.


* **Parameters**

    
    * **path** – base directory where to look for simulation from.


    * **quiet** – Switches out the output of the function. Default: False.



### pencil.sim.get.get_sims(path_root='.', depth=0, unhide_all=True, quiet=False)
Returns all found simulations as object list from all subdirs, not
following symbolic links.


* **Parameters**

    
    * **path_root** – base directory where to look for simulation from.


    * **depth of searching for simulations****, ****default is 1****,** (*depth*) – i.e. only one level deeper directories will be scanned.


    * **unhides all simulation found if True****, ****if False** (*unhide_all*) – hidden sim will stay hidden.


    * **quiet** – Switches out the output of the function. Default: False.


## pencil.sim.group module


### pencil.sim.group.group(simulations, groupby, sort=True, only_started=False, reverse=False)
Group simulation by a quantity. Each Simulation object can only be part of one group.


* **Parameters**

    
    * **simulations** – put here a Simulations object or a list of simulations [sim1, sim2, …]


    * **groupby** – put here the heyword after which the grouping shall happen


    * **sort** – set True to sort returned dictionary naturally


    * **only_started** – only group simulations that already has started



* **Returns**

    a dictionary with keywords are the group entries and values are lists of simulations in that group


## pencil.sim.is_sim_dir module


### pencil.sim.is_sim_dir.is_sim_dir(path='.')
Checks if a path is pointing at a pencil code simulation directory. Therefor, it checks the existance of start.in, run.in, src/cparam.local and src/Makefile.local

## pencil.sim.remesh module

Remesh mature simulation snapshot with [nx,ny,nz] dimensions onto new
simulation with new grid dimensions and optionally alternate cpu layout
copying the base simulation files, existing start output files.

uses:

    local_remesh to apply the interpolation onto a variable array
    get_dstgrid to derive the new grid layout
    src2dst_remesh to create the new simulation object and files


### pencil.sim.remesh.get_dstgrid(srch5, srcpar, dsth5, ncpus=[1, 1, 1], multxyz=[2, 2, 2], fracxyz=[1, 1, 1], srcghost=3, dstghost=3, dtype=<class 'numpy.float64'>, lsymmetric=True, quiet=True)
Call signature:

get_dstgrid(srch5, srcpar, dsth5, ncpus=[1,1,1], multxyz=[2,2,2],

    fracxyz=[1,1,1], srcghost=3, dstghost=3, dtype=np.float64,
    lsymmetric=True, quiet=True)

Keyword arguments:

*srch5*:

    hdf5 object from source simulation.

*srcpar*:

    simulation param dictionary object from source simulation.

*dsth5*:

    hdf5 object for destination simulation data.

*ncpus*:

    array of nprocx, nprocy, and nprocz to apply for new simulation.

*multxyz*:

    factors by which to multiply old sim dimensions yxz order.

*fracxyz*:

    factors by which to divide old sim dimensions yxz order.

*srcghost*:

    Number of ghost zones from the source order of accuracy (mx-nx)/2

*dstghost*:

    Number of ghost zones for the destination order of accuracy (mx-nx)/2

*dtype*:

    Precision used in destination simulation. Default double.

*lsymmetric*:

    Option to make non-periodic grid symmetric about old sim centre.
    Otherwise the lower boundary is retained from old sim grid.

*quiet*:

    Flag for switching of output.


### pencil.sim.remesh.local_remesh(var, xsrc, ysrc, zsrc, xdst, ydst, zdst, quiet=True)
Call signature:

local_remesh(var, xsrc, ysrc, zsrc, xdst, ydst, zdst, quiet=True)

Keyword arguments:

*var*:

    snapshot scalar numpy array of shape [mz,my,mx].



```
*
```

xsrc, ysrc, zsrc:

    grid x,y,z arrays from source simulation.

*xdst, ydst, zdst*:

    grid x,y,z arrays for destination simulation.

*quiet*:

    Flag for switching of output.


### pencil.sim.remesh.src2dst_remesh(src, dst, h5in='var.h5', h5out='var.h5', multxyz=[2, 2, 2], fracxyz=[1, 1, 1], srcghost=3, dstghost=3, srcdatadir='data/allprocs', dstdatadir='data/allprocs', dstprecision=[b'D'], lsymmetric=True, quiet=True, check_grid=True, OVERWRITE=False, optionals=True, nmin=32, rename_submit_script=False, MBmin=5.0, ncpus=[1, 1, 1], start_optionals=False, hostfile=None, submit_new=False, chunksize=1000.0, lfs=False, MB=1, count=1, size=1, rank=0, comm=None)
Call signature:

src2dst_remesh(src, dst, h5in=’var.h5’, h5out=’var.h5’, multxyz=[2,2,2],

    fracxyz=[1,1,1], srcghost=3, dstghost=3,
    srcdatadir=’data/allprocs’, dstdatadir=’data/allprocs’,
    dstprecision=[b’D’], lsymmetric=True, quiet=True,
    check_grid=True, OVERWRITE=False, optionals=True, nmin=32,
    rename_submit_script=False, MBmin=5.0, ncpus=[1,1,1],
    start_optionals=False, hostfile=None, submit_new=False)

Keyword arguments:

*src*:

    string relative or absolute path to source simulation.

*dst*:

    string relative or absolute path to destination simulation.

*h5in*:

    source simulation data file to be copied and remeshed.

*h5out*:

    destination simulation file to be written.

*multxyz*:

    factors by which to multiply old sim dimensions yxz order.

*fracxyz*:

    factors by which to divide old sim dimensions yxz order.

*srcghost*:

    Number of ghost zones from the source order of accuracy (mx-nx)/2

*dstghost*:

    Number of ghost zones for the destination order of accuracy (mx-nx)/2

*srcdatadir*:

    path from source simulation directory to data.

*dstdatadir*:

    path from destination simulation directory to data.

*dstprecision*:

    floating point precision settings [b’S’] or [b’D’].

*lsymmetric*:

    Option to make non-periodic grid symmetric about old sim centre.
    Otherwise the lower boundary is retained from old sim grid.

*quiet*:

    Flag for switching of output.

*check_grid*:

    Flag to run check on grid and cpu layout before executing remesh.

*OVERWRITE*:

    Flag to overwrite existing simulation directory and filesin dst.

*optionals*:

    Copy simulation files with True or specify list of names (string) for
    additional files from src sim directory.

*nmin*:

    Minimum length along coordinate after splitting by proc.



```
*
```

rename_submit_script:

    Edit lines in submission files vcopied from src to dst.
    Not yet operational.

*MBmin*:

    Minimum size in MB of data on a sinlge proc pf ncpus total processes.

*ncpus*:

    array of nprocx, nprocy, and nprocz to apply for new simulation.

*start_optionals*

    Copy simulation files output by start.x with True or specify list of
    names (string) for additional files from src sim data directory.



```
*
```

hostfile:

    Specify name of host config file argument in pc_build.
    Not yet operational.

*submit_new*:

    Execute changes to submission files, compile and run simulation.
    Not yet operational.

*chunksize*:

    Size in megabytes of snapshot variable before chunked remesh is used.

*lfs*:

    Flag to set the striping for large file sizes to imporve IO efficiency.

*MB*:

    Size of data to write contiguously before moving to new OST on lustre.

*count*:

    Number of OSTs across which the data will be shared for IO operations.

*comm*:

    MPI library calls

*rank*:

    Integer ID of processor

*size*:

    Number of MPI processes

## pencil.sim.simulation module

Contains the simulation class which can be used to directly create, access and
manipulate simulations.


### pencil.sim.simulation.simulation(\*args, \*\*kwargs)
Generate simulation object from parameters.
Simulation objects are containers for simulations. pencil can work with
several of them at once if stored in a simulations object.

Args for Constructor:

    path:   path to simulation, default = ‘.’
    hidden: set True to set hidden flag, default is False
    quiet:  suppress irrelevant output, default is False
    hard:   force update, default is False

Properties:

    self.name:             name of
    self.path:             path to simulation
    self.datadir:          path to simulation data-dir (./data/)
    self.pc_dir:           path to simulation pc-dir (./pc/)
    self.pc_datadir:       path to simulation pendir in datadir (data/pc/)
    self.components:       list of files which are necessary components of

    > the simulation

    self.optionals:        list of files which are optional components of

        the simulation

    self.start_components: list of files provided at the simulation start
    self.start_optionals:  list of optional files after the simulation start
    self.hidden:           Default is False, if True this simulation will

    > be ignored by pencil

    self.param:            list of param file
    self.grid:             grid object
    self.dim:              dim object
    self.tmp_dict:         temporal dictionary of stuff, will not be saved

## pencil.sim.simulations module

Contains the simulations class which can be used to store and perform actions on
multiple simulations at once.


### pencil.sim.simulations.simulations(\*args, \*\*kwargs)
Generate simulations object, which is a container for simulation objects.

Ways to use the Constructor:

    
    * no args:          create empty object, simulation objects can be added

        with add()


    * list, tuple:      provide a list of simulation objects or paths or names

        if one of the latter is provide, pc.get_sim()
        is used to generate simulation object from path or
        name

Properties:

    self.sims:          direct access on simulations list


#### self.add()
add a simulation object, provide simulation object
or name or path (pc.get_sim() is then used)


### self.sort           sort self.sims list by, default by name, but also()
different sorting algorithm are provided

## pencil.sim.sort module


### pencil.sim.sort.sort(simulations, sortby, only_started=False, reverse=False)
Sort simulations by a quantity.
Based on group.py


* **Parameters**

    
    * **simulations** – put here a Simulations object or a list of simulations [sim1, sim2, …]


    * **sortby** – put here the heyword after which the sorting shall happen


    * **only_started** – only sort simulations that already has started


    * **reverse** – reverse order



* **Returns**

    a list with simulation objects in their sorted order


## Module contents
