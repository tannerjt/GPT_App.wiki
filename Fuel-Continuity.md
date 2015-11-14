This layer represents how many fuel breaks are present that limit the ability of a fire to spread.  Trails, roads, and streams were used to represent these breaks.

Creation:

1. Polyline to raster operation on all layers (270m cell size)
1. Combine layers using weighted sum analysis (each layer has weight of 1)
1. Reclassify (0 breaks : 5 points, 1-2 breaks : 3 points, >2 breaks : 0 points)
1. Resample to 30 meter cell size

![Fuel continuity example](https://raw.githubusercontent.com/tannerjt/GPT_App/master/Presentation/main/imgs/Rasters/Fuel%20Continuity/fuel_continuity.png)
