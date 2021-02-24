# pencil.visu package

## Subpackages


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


## Submodules

## pencil.visu.animate_interactive module

Versatile interactive plotting routine for slices and tomography.


### pencil.visu.animate_interactive.animate_interactive(data, t=None, dim_order=(0, 1, 2), fps=10.0, title=None, xlabel='x', ylabel='y', font_size=24, color_bar=0, colorbar_label=None, sloppy=True, fancy=False, range_min=None, range_max=None, extent=[-1, 1, -1, 1], shade=False, azdeg=0, altdeg=65, arrowsX=None, arrowsY=None, arrows_resX=10, arrows_resY=10, arrows_pivot='mid', arrows_width=0.002, arrows_scale=5, arrows_color='black', plot_arrows_grid=False, movie_file=None, bitrate=1800, keep_images=False, figsize=(8, 7), dpi=300, \*\*kwimshow)
Assemble a 2D animation from a 3D array.

call signature:

animate_interactive(data, t=None, dim_order=(0, 1, 2),

    fps=10.0, title=None, xlabel=’x’, ylabel=’y’,
    font_size=24, color_bar=0, colorbar_label=None,
    sloppy=True, fancy=False,
    range_min=None, range_max=None, extent=[-1, 1, -1, 1],
    shade=False, azdeg=0, altdeg=65,
    arrowsX=None, arrowsY=None, arrows_resX=10, arrows_resY=10,
    arrows_pivot=’mid’, arrows_width=0.002, arrows_scale=5,
    arrows_color=’black’, plot_arrows_grid=False,
    movie_file=None, bitrate=1800, keep_images=False,
    figsize=(8, 7), dpi=300,


    ```
    **
    ```

    kwimshow)

Assemble a 2D animation from a 3D array. *data* has to be a 3D array of
shape [nt, nx, ny] and who’s time index has the same dimension as *t*.
The time index of *data* as well as its x and y indices can be changed
via *dim_order*.

Keyword arguments:

*dim_order*:

    Ordering of the dimensions in the data array (t, x, y).

*fps*:

    Frames per second of the animation.

*title*:

    Title of the plot.

*xlabel*:

    Label of the x-axis.

*ylabel*:

    Label of the y-axis.

*font_size*:

    Font size of the title, x and y label.
    The size of the x- and y-ticks is 0.5\*font_size and the colorbar ticks’
    font size is 0.5\*font_size.

*color_bar*: [ 0 | 1 ]

    Determines how the colorbar changes:
    (0 - no cahnge; 1 - adapt extreme values).

*colorbar_label*:

    Label of the color bar.

*sloppy*: [ True | False ]

    If True the update of the plot lags one frame behind. This speeds up the
    plotting.

*fancy*: [ True | False ]

    Use fancy font style.

*range_min*, *range_max*:

    Range of the colortable.

*extent*: [ None | (left, right, bottom, top) ]

    Limits for the axes (domain).

*shade*: [ False | True ]

    If True plot a shaded relief instead of the usual colormap.
    Note that with this option cmap has to be specified like
    cmap = plt.cm.hot instead of cmap = ‘hot’. Shading cannot
    be used with the color_bar = 0 option.

*azdeg*, *altdeg*:

    Azimuth and altitude of the light source for the shading.

*arrowsX*:

    Data containing the x-component of the arrows.

*arrowsY*:

    Data containing the y-component of the arrows.

*arrows_resXY*:

    Plot every arrows_resXY arrow in x and y.

*arrows_pivot*: [ ‘tail’ | ‘middle’ | ‘tip’ ]

    The part of the arrow that is used as pivot point.

*arrows_width*:

    Width of the arrows.

*arrows_scale*:

    Scaling of the arrows.

*arrows_color*:

    Color of the arrows.

*plot_arrows_grid*: [ False | True ]

    If ‘True’ the grid where the arrows are aligned to is shown.

*movie_file*: [ None | string ]

    The movie file where the animation should be saved to.
    If ‘None’ no movie file is written. Requires ‘ffmpeg’ to be installed.

*bitrate*:

    Bitrate of the movie file. Set to higher value for higher quality.

*keep_images*: [ False | True ]

    If ‘True’ the images for the movie creation are not deleted.

*figsize*:

    Size of the figure in inches.

*dpi*:

    Dots per inch of the frame.



```
**
```

kwimshow:

    Remaining arguments are identical to those of pylab.imshow. Refer to that help.

## pencil.visu.animate_multislices module


### pencil.visu.animate_multislices.animate_multislices(field=['uu1'], datadir='data/', proc=-1, extension='xz', format='native', tmin=0.0, tmax=1e+38, amin=0.0, amax=1.0, transform='plane[0]', oldfile=False, outfile='')
read a list of 2D slice files, combine them, and assemble an animation.

Options:

> field — list of variables to slice
> datadir — path to data directory
> proc — an integer giving the processor to read a slice from
> extension — which plane of xy,xz,yz,Xz. for 2D this should be overwritten.
> format — endian. one of little, big, or native (default)
> tmin — start time
> tmax — end time
> amin — minimum value for image scaling
> amax — maximum value for image scaling
> transform — insert arbitrary numerical code to combine the slices
> outfile — if set, write the slice values in the text file

## pencil.visu.animate_slices module


### pencil.visu.animate_slices.animate_slices(field='uu1', datadir='data/', proc=-1, extension='xz', format='native', tmin=0.0, tmax=1e+38, wait=0.0, amin=0.0, amax=1.0, transform='', oldfile=False)
read 2D slice files and assemble an animation.

Options:

> field — which variable to slice
> datadir — path to data directory
> proc — an integer giving the processor to read a slice from
> extension — which plane of xy,xz,yz,Xz. for 2D this should be overwritten.
> format — endian. one of little, big, or native (default)
> tmin — start time
> tmax — end time
> amin — minimum value for image scaling
> amax — maximum value for image scaling
> transform — insert arbitrary numerical code to modify the slice
> wait — pause in seconds between animation slices

## pencil.visu.animate_slices_compareruns module


### pencil.visu.animate_slices_compareruns.animate_slices_compareruns(field='uu1', datadir1='data/', datadir2='data/', proc=-1, extension='xz', format='native', tmin=0.0, tmax=1e+38, wait=0.0, amin=0.0, amax=1.0, transform='', oldfile=False, makemovie=False)
read 2D slice files from two different runs
note that the runs must have same precision and sizes

Options:

> field — which variable to slice
> datadir1 — path to data directory of first simulation
> datadir2 — path to data directory of second imulation
> proc — an integer giving the processor to read a slice from
> extension — which plane of xy,xz,yz,Xz. for 2D this should be overwritten.
> format — endian. one of little, big, or native (default)
> tmin — start time
> tmax — end time
> amin — minimum value for image scaling
> amax — maximum value for image scaling
> transform — insert arbitrary numerical code to modify the slice
> wait — pause in seconds between animation slices
> makemovie — assemble an animation if makemovie option is set

## pencil.visu.animate_slices_maketomovie module


### pencil.visu.animate_slices_maketomovie.make_movie(field='uu1', datadir='data/', proc=-1, extension='xz', format='native', tmin=0.0, tmax=1e+38, amin=0.0, amax=1.0, transform='', oldfile=False)
read 2D slice files and assemble an animation in a mpg movie.

Quickly written from the example at [http://matplotlib.sourceforge.net/faq/howto_faq.html](http://matplotlib.sourceforge.net/faq/howto_faq.html)

Options:

> field — which variable to slice
> datadir — path to data directory
> proc — an integer giving the processor to read a slice from
> extension — which plane of xy,xz,yz,Xz. for 2D this should be overwritten.
> format — endian. one of little, big, or native (default)
> tmin — start time
> tmax — end time
> amin — minimum value for image scaling
> amax — maximum value for image scaling
> transform — insert arbitrary numerical code to modify the slice

## pencil.visu.animate_time_slices module


### pencil.visu.animate_time_slices.time_slices(field=['uu1'], datadir='data/', proc=-1, extension='xz', format='native', tmin=0.0, tmax=1e+38, amin=0.0, amax=1.0, transform='plane[0]', dtstep=1, deltat=0, oldfile=False, outfile='')
read a list of 1D slice files, combine them, and plot the slice in one dimension, and time in the other one.

Options:

> field — list of variables to slice
> datadir — path to data directory
> proc — an integer giving the processor to read a slice from
> extension — which plane of xy,xz,yz,Xz. for 2D this should be overwritten.
> format — endian. one of little, big, or native (default)
> tmin — start time
> tmax — end time
> amin — minimum value for image scaling
> amax — maximum value for image scaling
> transform — insert arbitrary numerical code to combine the slices
> dtstep — only plot every dt step
> deltat — if set to nonzero, plot at fixed time interval rather than step
> outfile — if set, write the slice values in the text file

## pencil.visu.lic module


### pencil.visu.lic.lic(vectorfield, filepath='.', filename='tmp', cmap='bone', kernellen=31, DPI=300, SIZE=(1024, 1024), PNG=True, EPS=False, PDF=False, FIG_BACKGROUND='white', DEBUG=True)
Plotting a vector field in Line Integral Convolution style.


* **Parameters**

    
    * **vectorfield** – put vectorfield here, shape is: [Nx, Ny, 2]


    * **filepath** – where to store imapge


    * **filename** – image name


    * **cmap** – put colormap here


    * **kernellen** – ??? whats this good for?


    * **DPI** – set dpi


    * **size** – in inches


## pencil.visu.rvid_box module

This script contains three functions, whereas plot_box is the only function
that needs to be called by the user.
One can call plot_box from a Python interpreter after importing rvid_box.py.
An example call: plot_box(field=’lnTT’, slice=50, datadir=<path>, unit=’temperature’).
The output image will be saved to directory visu/images/.

The details of the three functions are listed as follows:

1) plot_box : the main function to plot cube objects by assembling slice_xy, slice_xy2, slice_xz and slice_yz together,
it calls read_slices first then plot.

Arguments:

field — a string variable, indicating which variable to slice.

datadir — a string variable, indicating the path to the data directory.

proc — an integer giving the processor to read a slice from.

scale — a string variable, the scale of the colorbar; default is regular scale,

    can be changed to logarithmic by setting it ‘log’ (the base number is 10).

quiet — a boolean variable, print debug information.

slice — the sequential integer number of a slice in given period (starting from 0), default is the first slice (slice 0),

    can be set to ‘-1’ to generate all slices in given period.

colorscale — a string variable,  color scale for the plot. Default is ‘Hot’.

    Plotly supports most matplotlib colormaps and you can customize a colorscale on your own.
    See [https://plot.ly/python/colorscales/](https://plot.ly/python/colorscales/) for more information.

unit — a string variable, define the unit of the colorbar, shown on its title.

axestitle — a three-tuple indicating the title of x, y and z axis. It is ‘x’, ‘y’, ‘z’ by default.

viewpoint — a three-tuple indicating the viewpoint of the center of the box (default is (0, 0, 0),

    you can change the center in the layout of the figure in function plot()).

imageformat — a string variable, indicating the format of the output image. Set to ‘png’ by default.

    It supports png, jpeg, webp, svg and pdf format.


1. pcn.read.slices: read the four slices


2. plot: plot cube objects


### pencil.visu.rvid_box.plot(slice_obj, fields, xyzplane, itt, it, quiet=True, figdir='./images/', imageformat='png', norm='linear', colorscale='RdBu', color_levels=None, color_range=None, viewpoint=(-1.35, -2.1, 0.5), offset=5.0, margin=(20, 20, 30, 0), autosize=False, image_dim=(800, 500), visxyz=[True, True, True], axestitle=('x', 'y', 'z'), xyz=None, cbar_label='', cbar_loc=1.0, cbar_label_pos='right', time=0, textxy=(0, 0), unit='', isd=3, fontsize=25)

* **Parameters**

    
    * **--- a numpy array****, ****data of a yz slice.** (*yzslices*) – 


    * **--- a numpy array****, ****data of a xy slice.** (*xyslices*) – 


    * **--- a numpy array****, ****data of a xz slice.** (*xzslices*) – 


    * **--- a numpy array****, ****data of a xy2 slice.** (*xy2slices*) – 


    * **--- a string variable****, ****scale of the colorbar; default is regular scale****,** (*scale*) – can be changed to logarithmic by setting it ‘log’ (the base number is 10).


    * **--- the sequential integer number of a slice in given period** (*slice*) – default is the first slice (slice 0), can be set to ‘-1’ to generate all slices in given period.


    * **--- a string variable****,  ****color scale for the plot. Default is 'Hot'.** (*colorscale*) – Plotly supports most Matplotlib colormaps and you can customize a colorscale on your own.
    See [https://plot.ly/python/colorscales/](https://plot.ly/python/colorscales/) for more information.


    * **--- a string variable****, ****define the unit of the colorbar****, ****shown on its title.** (*unit*) – 


    * **--- a three-tuple indicating the title of x****, ****y and z axis. It is 'x'****, ****'y'****, ****'z' by default.** (*axestitle*) – 


    * **--- a three-tuple indicating the viewpoint of the center of the box** (*viewpoint*) – you can change the center in the layout of the figure in function plot()).


    * **--- a string variable****, ****which variable to slice.** (*field*) – 


    * **--- a double variable****, ****the simulation time when the data to be plotted is generated.** (*time*) – 


    * **--- a three-tuple indicating the value range of the three axes.** (*xyz*) – 


    * **--- a double variable****, ****the offset of xy2 slice below the box.** (*offset*) – It is set to 2 by default, meaning the xy2 slice is located below the box by half of the height of the box.


    * **--- a string variable****, ****indicating the format of the output image. Set to 'png' by default.** (*imageformat*) – It supports png, jpeg, webp, svg and pdf format.



### pencil.visu.rvid_box.plot_box(slice_obj, fields=['uu1'], datadir='./data/', proc=-1, xyzplane=[], quiet=True, oldfile=False, tstart=0.0, tend=1e+38, islice=-1, imageformat='png', figdir='./images/', colorscale='Hot', norm='linear', color_range=None, color_levels=None, viewpoint=(-1.35, -2.1, 0.5), offset=5.0, margin=(20, 20, 30, 0), autosize=False, image_dim=(800, 500), visxyz=[True, True, True], axestitle=('x', 'y', 'z'), xyz=None, cbar_label='$u_x\\\\,[{\\\\rm km s}^{-1}]$', cbar_loc=1.0, cbar_label_pos='top', timestamp=False, textxy=(0, 0), unit='', isd=2, fontsize=25)
## Module contents

Visualization routine.
