Let's use this space to talk TopoFlow!

## Notes

We originally pulled TopoFlow files from **/usr/local/cca-tools/projects/topoflow/3.1/src/share/cmt** 
on **beach**.
There are additional TopoFlow examples in **/home/csdms/models/topoflow/3.1/share/data**.

We should talk to Jon Goodall about what he'd like from TopoFlow in WMT.

## General Issues

1. Track down netCDF issues. (Sometimes TopoFlow complains that it
   can't write a netCDF file.)

   Example: Error occurs in calling **test_erode_d8_global.py**. See **topoflow/utils/model_output.py**, line 175. Failure when `var_name` = 'code', with `units_name` = 'none'. It's `units_name` that's causing the problem. Commenting out line 177 allows the netCDF file to be written.



1. What to do about components with adaptive time steps? Nothing?
1. We should test *every* exchange item for *every* component to make
   sure they work. I've found a number of exchange items that are
   listed, but don't exist in the TopoFlow source code.
1. We should talk to @overeem about her old TopoFlow labs from CMT,
   and how they can be translated to WMT. [@Elchin is doing this.]
1. I bet we could auto-generate **.rti** files from input
   parameters. This would save the user from the annoying upload.
1. We should test coupling between components. [@mdpiper has
   coupled Meteorology and SnowDegreeDay]
1. The following components should be disabled (and I don't have a 
   clever way of doing this yet; I've just deleted them from the 
   clone of the component_metadata repo in the WMT database server.):
    - DataHIS
    - InfilBeven
    - TestService

## Diversions and DiversionsFraction

The Diversions and DiversionsFraction components uses source, sink and canal information files. 
Can't find any.  
**Update**: I found sources and canals files in **/home/csdms/models/topoflow/3.1/share/data**.
I think we could use them to make a sample sinks file, as well.

Diversions doesn't have an `n_steps` parameter. A comment near the top of **diversions_base.py** leads me to believe that the component only executes once. Otherwise, how does it know when to stop? It does have a `dt` parameter.  
**Update**: The sources file has `nt` and `nt_max` parameters (where `t` = time).

Should the Diversions component have exchange items?
I think Diversions should be nixed as a component.

## D8_Local and D8_Global

Should the D8_Local component provide the flow codes and initial DEM used by Erode_D8_Local? 
It currently doesn't provide any exchange items. 
However, the DEM it produces can be uploaded manually into the Erode component.

## InfilRichards1D

In other TopoFlow components, 
if a parameter is a scalar,
its value is broadcast across the 2D grid used by the component.
In InfilRichards1D, 
the scalar value is instead broadcast across a 1D array
with size equal to the sum of `nz_val[i]` for `i` in `n_layers`
(e.g., in the Treynor example,
`n_layers` is 3 and each `nz_val` is 20, 
so the size of the array is 60.)
This doesn't work with the Babelized `get_value` method,
which expects variables to have the size of the grid
(e.g., 1276 in the Treynor example).

## Erode_D8_Local and Erode_D8_Global

The Erode components use years as the time step unit,
while most of the other components use seconds.
We'll have to translate the time units
if we want the Erode components to couple with the others.
@mcflugen has done something like this for HydroTrend.

It looks like Erode_D8_Global is not producing output files
based on the exchange items; e.g., 
**land_surface__initial_elevation.nc**.

## TopoFlow

The TopoFlow component was the driver in CMT.
Though it's not necessary here,
it does have settings for specifying the stop condition.
We should figure out how to implement these stop conditions
and propagate them to any components that are coupled
to this component.

## GC2D

Fails to produce output with error:

```
File "/home/csdms/wmt/topoflow.0/cache/topoflow-12d38ce246/topoflow/components/gc2d.py", line 844, in mass_balance
    (MASS_BALANCE_TOGGLE == MassBalance.D18O_TIME_SERIES):
	AttributeError: class MassBalance has no attribute 'D18O_TIME_SERIES'
```

Also, there's something amiss with time stepping.
For example:

```
In [1]: from cmt.components import GC2D

In [2]: component = GC2D()

In [3]: component.initialize('ice_gc2d.cfg')

Ice component: Initializing...
Reading GC2D input from grid file...
Imported netCDF4 version: 1.1.9

In [4]: component.get_start_time()
Out[4]: 0.0

In [5]: component.get_end_time()
Out[5]: 1.0

In [6]: component.get_current_time()
Out[6]: 0.0

In [7]: component.update(1.0)
/home/csdms/wmt/topoflow.0/cache/topoflow-12d38ce246/topoflow/components/gc2d.py:500: RuntimeWarning: invalid value encountered in divide
  xcmpnt = numpy.choose( numpy.abs(taubX)<1e-5 , ( taubxX / taubX , 0. ) )
/home/csdms/wmt/topoflow.0/cache/topoflow-12d38ce246/topoflow/components/gc2d.py:501: RuntimeWarning: invalid value encountered in divide
  ycmpnt = numpy.choose( numpy.abs(taubY)<1e-5 , ( taubyY / taubY , 0. ) )
/home/csdms/wmt/topoflow.0/cache/topoflow-12d38ce246/topoflow/utils/ncgs_files.py:435: FutureWarning: comparison to `None` will result in an elementwise object comparison in the future.
  if (time == None):
  /home/csdms/wmt/topoflow.0/opt/conda/envs/wmt/lib/python2.7/site-packages/numpy/core/fromnumeric.py:2507: VisibleDeprecationWarning: `rank` is deprecated; use the `ndim` attribute or function instead. To find the rank of a matrix see `numpy.linalg.matrix_rank`.
  VisibleDeprecationWarning)

In [8]: component.get_current_time()
Out[8]: 4.400439999999998

In [9]: component.update(1.0)

In [10]: component.get_current_time()
Out[10]: 4.800479999999998

In [11]: component.update(1.0)

In [12]: component.get_current_time()
Out[12]: 5.200519999999997
```

## Channels components

@peckhams mentions, in the [Model_help](http://csdms.colorado.edu/wiki/Model_help:TopoFlow-Channels-Diffusive_Wave) pages,
that all channels components should use grids as inputs.
We default to scalars.
