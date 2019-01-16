Welcome to the quadmesh wiki!


# Examples

We can very simply use polygons to specify a non-rectangular extent of a mesh. Here there's no underlying classification of the mesh area by polygon, we just replace it with topography. But, the data is in two different projections, we natively get the polygon projection and only mesh elements where polygons cover it. 


```R
x <- raster::rasterize(inlandwaters[-5, ], raster(inlandwaters[-5, ], nrows = 300, ncols = 300))
y <- quadmesh(x, z = etopo, na.rm = TRUE)
rgl.clear()
shade3d(y, col = "grey"); aspect3d(1, 1, .2); rglwidget()
```
