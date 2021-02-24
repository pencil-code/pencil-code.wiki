# pencil.tool_kit package

## Submodules

## pencil.tool_kit.field_skeleton module

Classes for determining the structure of the field’s skeleton, i.e. null points,
separatrix layers and separators using the trilinear method by
Haynes-Parnell-2007-14-8-PhysPlasm ([http://dx.doi.org/10.1063/1.2756751](http://dx.doi.org/10.1063/1.2756751)) and
Haynes-Parnell-2010-17-9-PhysPlasm ([http://dx.doi.org/10.1063/1.3467499](http://dx.doi.org/10.1063/1.3467499)).


### class pencil.tool_kit.field_skeleton.NullPoint()
Bases: `object`

Contains the position of the null points and the finding routine.


#### find_nullpoints(var, field)
Find the null points to the field ‘field’ with information from ‘var’.

call signature:

> find_nullpoints(var, field)

Arguments:

*var*:

    The var object from the read.var routine.

*field*:

    The vector field name.


#### read_vtk(datadir='data', file_name='nulls.vtk')
Read the null point from a vtk file.

call signature:

> read_vtk(datadir=’data’, file_name=’nulls.vtk’)

Arguments:

*datadir*:

    Origin data directory.

*file_name*:

    Origin file name.


#### write_vtk(datadir='data', file_name='nulls.vtk', binary=False)
Write the null point into a vtk file.

call signature:

> write_vtk(datadir=’data’, file_name=’nulls.vtk’, binary=False)

Arguments:

*datadir*:

    Target data directory.

*file_name*:

    Target file name.

*binary*:

    Write file in binary or ASCII format.


### class pencil.tool_kit.field_skeleton.Separatrix()
Bases: `object`

Contains the separatrix layers and methods to find them.


#### find_separatrices(var, field, null_point, delta=0.1, iter_max=100, ring_density=8)
Find the separatrices to the field ‘field’ with information from ‘var’.

call signature:

> find_separatrices(var, field, null_point, delta=0.1,

>     iter_max=100, ring_density=8)

Arguments:

*var*:

    The var object from the read_var routine.

*field*:

    The vector field.

*null_point*:

    NullPoint object containing the magnetic null points.

*delta*:

    Step length for the field line tracing.

*iter_max*:

    Maximum iteration steps for the fiel line tracing.

*ring_density*:

    Density of the tracer rings.


#### read_vtk(datadir='data', file_name='separatrices.vtk')
Read the separatrices from a vtk file.

call signature:

> read_vtk(datadir=’data’, file_name=’separatrices.vtk’)

Arguments:

*datadir*:

    Origin data directory.

*file_name*:

    Origin file name.


#### write_vtk(datadir='data', file_name='separatrices.vtk', binary=False)
Write the separatrices into a vtk file.

call signature:

> write_vtk(datadir=’data’, file_name=’separatrices.vtk’, binary=False)

Arguments:

*datadir*:

    Target data directory.

*file_name*:

    Target file name.

*binary*:

    Write file in binary or ASCII format.


### class pencil.tool_kit.field_skeleton.Spine()
Bases: `object`

Contains the spines of the null points and their finding routines.


#### find_spines(var, field, null_point, delta=0.1, iter_max=100)
Find the spines to the field ‘field’ with information from ‘var’.

call signature:

> find_spines(var, field, null_point, delta=0.1, iter_max=100)

Arguments:

*var*:

    The var object from the read_var routine.

*field*:

    The vector field.

*null_point*:

    NullPoint object containing the magnetic null points.

*delta*:

    Step length for the field line tracing.

*iter_max*:

    Maximum iteration steps for the fiel line tracing.


#### read_vtk(datadir='data', file_name='spines.vtk')
Read the spines from a vtk file.

call signature:

> read_vtk(datadir=’data’, file_name=’spines.vtk’)

Arguments:

*datadir*:

    Target data directory.

*file_name*:

    Target file name.


#### write_vtk(datadir='data', file_name='spines.vtk', binary=False)
Write the spines into a vtk file.

call signature:

> write_vtk(datadir=’data’, file_name=’spines.vtk’, binary=False)

Arguments:

*datadir*:

    Target data directory.

*file_name*:

    Target file name.

*binary*:

    Write file in binary or ASCII format.

## Module contents

Specialized tools that are of use to a limited number of users only.
