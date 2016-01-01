SpeciesgeocodeR has several functions to visualize species richness patterns.

##Mapping species richness in Polygons
Use `MapRichness` to map species numbers in each polygon, using a continuous or discrete colour scheme.

```{r, warning = F, fig.width = 5, fig.height = 5}
data(lemurs)
data(mdg_biomes)

outp <- SpGeoCod(lemurs, mdg_biomes, areanames = "name")

MapRichness(outp, leg = "continuous", xlim = c(42,52), ylim = c(-27, -10))
MapRichness(outp, leg = "discrete", show.occ = T, xlim = c(42,52), ylim = c(-27, -10))
```

##Richness grids
Use `RichnessGrid` to produce a raster with species number per grid cell or the number of occurrences per grid cell, and `MapGrid` to visualize the grid in the geographic context.

```{r, warning = F, fig.width = 7, fig.height = 5}
data(lemurs)
data(mdg_biomes)

limits <- c(42, 52, -27, -10)
lemurs.spnum <- RichnessGrid(lemurs, limits, reso = 30, type = "spnum") #species number

lemurs.abu <- RichnessGrid(lemurs, limits,reso = 30, type = "abu") #occurrence number
par(mfrow = c(1,2))
MapGrid(lemurs.spnum)
title("Species number")

MapGrid(lemurs.abu)
title("Occurrences")
```
  
##Species richness from ranges
Richness estimates based on range polygons instead of point occurrences can give more adequate estimate of species richness, if occurrence data are scarce. The `RangeRichness` function can be used to calculate species richness based on range polygons. Here, we will use the polygons calculated from the point occurrences of the previous example.
```{r, warning = F, fig.width = 5, fig.height = 5}

bb <- RangeRichness(shp, limits = c(42, 52, -27, -10), reso = 30)
MapGrid(bb, col = rev(heat.colors(12)))
```



