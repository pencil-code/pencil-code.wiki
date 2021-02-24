# pencil package

## Subpackages


* pencil.backpack package


    * Submodules


    * pencil.backpack.in_ipynb module


    * pencil.backpack.module_exists module


    * pencil.backpack.pidly module


    * pencil.backpack.printProgressBar module


    * Module contents


* pencil.calc package


    * Submodules


    * pencil.calc.Reynolds module


    * pencil.calc.accuracy module


    * pencil.calc.aver2h5 module


    * pencil.calc.draglift module


    * pencil.calc.fill_gaps_in_grid module


    * pencil.calc.part_to_grid module


    * pencil.calc.streamlines module


    * pencil.calc.tensors module


    * Module contents


* pencil.diag package


    * Subpackages


        * pencil.diag.particle package


            * Submodules


            * pencil.diag.particle.diffusion module


            * pencil.diag.particle.dispersion_and_drift module


            * pencil.diag.particle.gas_velco_at_particle_pos module


            * pencil.diag.particle.gas_velo_at_particle_pos module


            * Module contents


    * Submodules


    * pencil.diag.fixed_points module


    * pencil.diag.gas_alpha module


    * pencil.diag.tracers module


    * Module contents


* pencil.export package


    * Submodules


    * pencil.export.arrays2d_to_vtk module


    * pencil.export.arrays3d_to_vtk module


    * pencil.export.create_h5 module


    * pencil.export.particles_to_vtk module


    * pencil.export.pc2vtk module


    * Module contents


* pencil.io package


    * Submodules


    * pencil.io.change_value_in_file module


    * pencil.io.debug_breakpoint module


    * pencil.io.dill_exists module


    * pencil.io.dill_load module


    * pencil.io.dill_save module


    * pencil.io.exists_file module


    * pencil.io.fort2h5 module


    * pencil.io.get_systemid module


    * pencil.io.get_value_from_file module


    * pencil.io.local_fort2h5 module


    * pencil.io.mkdir module


    * pencil.io.npfile module


    * pencil.io.pc_hdf5 module


    * pencil.io.pkl_exists module


    * pencil.io.pkl_load module


    * pencil.io.pkl_save module


    * pencil.io.remove_files module


    * pencil.io.rename_in_submit_script module


    * pencil.io.snapshot module


    * pencil.io.timestamp module


    * pencil.io.walklevel module


    * Module contents


* pencil.ism_dyn package


    * Submodules


    * pencil.ism_dyn.derived_h5 module


    * pencil.ism_dyn.get_masks module


    * pencil.ism_dyn.get_stats module


    * pencil.ism_dyn.ism_cooling module


    * pencil.ism_dyn.ism_sedov_taylor module


    * Module contents


* pencil.math package


    * Subpackages


        * pencil.math.derivatives package


            * Submodules


            * pencil.math.derivatives.der module


            * pencil.math.derivatives.der_4th_order_w_ghosts module


            * pencil.math.derivatives.der_6th_order_w_ghosts module


            * pencil.math.derivatives.div_grad_curl module


            * pencil.math.derivatives.simple_centered module


            * Module contents


    * Submodules


    * pencil.math.Helmholtz module


    * pencil.math.general module


    * pencil.math.integration module


    * pencil.math.interpolation module


    * pencil.math.primes module


    * pencil.math.structure_function module


    * pencil.math.transform module


    * pencil.math.vector_multiplication module


    * Module contents


* pencil.read package


    * Submodules


    * pencil.read.averages module


    * pencil.read.dim module


    * pencil.read.grid module


    * pencil.read.index module


    * pencil.read.ogdim module


    * pencil.read.ogvar module


    * pencil.read.param module


    * pencil.read.pdim module


    * pencil.read.pencil_record_types module


    * pencil.read.phiaverages module


    * pencil.read.power module


    * pencil.read.pstalk module


    * pencil.read.pvar module


    * pencil.read.slices module


    * pencil.read.ts module


    * pencil.read.var module


    * pencil.read.zprof module


    * Module contents


* pencil.sim package


    * Submodules


    * pencil.sim.get module


    * pencil.sim.group module


    * pencil.sim.is_sim_dir module


    * pencil.sim.remesh module


    * pencil.sim.simulation module


    * pencil.sim.simulations module


    * pencil.sim.sort module


    * Module contents


* pencil.tool_kit package


    * Submodules


    * pencil.tool_kit.field_skeleton module


    * Module contents


* pencil.visu package


    * Subpackages


        * pencil.visu.internal package


            * Submodules


            * pencil.visu.internal.MinorSymLogLocator module


            * pencil.visu.internal.calc_lims module


            * pencil.visu.internal.export_fig module


            * pencil.visu.internal.prepare_fig module


            * Module contents


        * pencil.visu.lic_internal package


            * Submodules


            * pencil.visu.lic_internal.lic module


            * pencil.visu.lic_internal.lic_demo module


            * pencil.visu.lic_internal.lic_internal module


            * pencil.visu.lic_internal.setup module


            * Module contents


    * Submodules


    * pencil.visu.animate_interactive module


    * pencil.visu.animate_multislices module


    * pencil.visu.animate_slices module


    * pencil.visu.animate_slices_compareruns module


    * pencil.visu.animate_slices_maketomovie module


    * pencil.visu.animate_time_slices module


    * pencil.visu.lic module


    * pencil.visu.rvid_box module


    * Module contents


## Module contents

The __init__ file is used not only to import the sub-modules, but also to
set everything up properly.


### pencil.check_dependencies()
Check if dependencies are fullfilled for pencil.


### pencil.get_sim(path='.', quiet=True)
Return simulation object from ‘path, if already existing, or creates new
simulation object from path, if its as simulation.


* **Parameters**

    
    * **path** – Base directory where to look for simulation from.


    * **quiet** – Switches out the output of the function. Default: False.



### pencil.get_sims(path_root='.', depth=1, unhide_all=False, quiet=True)
Returns all found simulations as object list from all subdirs, not
following symbolic links.


* **Parameters**

    
    * **path_root** – Base directory where to look for simulation from.


    * **depth** – Depth of searching for simulations, default is 1,
    i.e. only one level deeper directories will be scanned.


    * **unhide_all** – Unhides all simulation found if True, if False (default)
    hidden sim will stay hidden.


    * **quiet** – Switches out the output of the function. Default: True.
