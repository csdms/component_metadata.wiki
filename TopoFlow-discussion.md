Let's use this space to talk TopoFlow!

# Issues

1. Should the Diversions component have exchange items?
1. The Diversions and DiversionsFraction components need (?) source, sink and canal information files. Can't find any.
1. Diversions doesn't have an `n_steps` parameter. A comment near the top of **diversions_base.py** leads me to believe that the component only executes once. Otherwise, how does it know when to stop? It does have a `dt` parameter.
1. Track down netCDF issues (sometimes TopoFlow complains that it can't write a netCDF file. Yet it does.)
1. What to do about components with adaptive time steps? Nothing?
1. Should the D8_Local component provide the flow codes and initial DEM used by Erode_D8_Local? It currently doesn't provide any exchange items. However, the DEM it produces can be uploaded manually into the Erode component.