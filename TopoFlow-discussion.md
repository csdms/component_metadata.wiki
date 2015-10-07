Let's use this space to talk TopoFlow!

## General Issues

1. Track down netCDF issues (sometimes TopoFlow complains that it
   can't write a netCDF file. Yet it does.)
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

The Diversions and DiversionsFraction components need (?) source, sink and canal information files. Can't find any.

Diversions doesn't have an `n_steps` parameter. A comment near the top of **diversions_base.py** leads me to believe that the component only executes once. Otherwise, how does it know when to stop? It does have a `dt` parameter.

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