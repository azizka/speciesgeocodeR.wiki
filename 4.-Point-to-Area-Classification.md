##Standard analysis
The `SpGeoCod` function classifies all occurrences to the respective areas and calculates summary statistics. For larger data sets this might take a moment. The results can be explored with `summary` or `plot`.

```{r, warning = F, fig.width = 7, fig.height = 6}
data(lemurs)
data(mdg_biomes)

outp <- SpGeoCod(lemurs, mdg_biomes, areanames = "name")

summary(outp)
plot(outp, mar = c(8,4,4,4))
```
  
The `plot` function can visualize multiple results, depending on the `plottype` argument, including species number per area, occurrences per species per area, occurrences per area per species or maps for each species and each area. See `?plot.spgeoOUT` for details. For example species occurrences per polygon:
```{r, warning = F, fig.width = 7, fig.height = 8}
par(mfrow = c(2,2), mar = c(8,4,4,4))
plot(outp, plottype = "polygons")
````

Or a map of occurrences per polygon:
```{r, warning = F, fig.width = 7, fig.height = 7}
par(mfrow = c(2,2), mar = c(8,4,4,4))
plot(outp, plottype = "mappolygons")
````

###SpeciesGeoCoder
The `SpeciesGeoCoder` function provides a wrapper to run an entire classification from text input to the standard output files in the working directory with one line of code.
```{r, warning = F, eval = F}
SpeciesGeoCoder(lemurs, mdg_biomes, areanames = "name")
````

##Minimum Occurrence Thresholds
For widespread species, or if the data quality is questionable, it can be of interest to set a minimum number of occurrences that a species needs to be counted as present in a given area. The `occ.thresh` argument allows you to set a minimum percentage of occurrences. For example, we can code lemur species as present in a biome only if at least 10 percent of the occurrences of this species occur in the given biome:

```{r, eval = F}
data(lemurs)
data(mdg_biomes)

outp <- SpGeoCod(lemurs, mdg_biomes, areanames = "name", occ.thresh = 10)
```

##Elevations Thresholds
It is often desirable to include elevation as a proxy for environmental conditions into the area classification (i.e. consider highland and lowland species differently). You can do this by setting the `elevation` argument of `SpeciesGeoCoder` or `SpGeoCod` to TRUE and providing one or several elevation thresholds with the `threshold` argument. The output will then be a list of spgeoOUT objects according to the elevation thresholds. You can write the results to the working directory directly from the list using `WriteOut` or explore the objects further in R. If you are for example interested in highland and lowland rain forest species you can include a 500m, 1000m and 2000m threshold on the example dataset (strictly speaking it will divide the occurrences, but the result will be the same). **This will download large elevation data files from (http://srtm.csi.cgiar.org) to the working directory and might take long time for large datasets.**

```{r, warning = F, fig.width = 7, fig.height = 7}
data(lemurs)
data(mdg_biomes)
outp <- SpGeoCod(lemurs, mdg_biomes, areanames = "name",
                 elevation = T, threshold = c(500, 1000, 1500))

#write to working directory
WriteOut(outp)

#plot species numbers at all elevation intervals
par(mar = c(8,4,4,4), mfrow = c(2,2))
for(i in 1:length(outp)){
  plot(outp[[i]], plottype = "speciesrichness", main = names(outp)[[i]])
  title(names(outp)[[i]])
}
```

##WWF Ecoregions and Biomes
Biomes, as potentially biologically meaningful units, are of special interest in biogeography. You can directly use the WWF ecoregions (`areanames = "ECO_NAME"`) and biomes (`areanames = "BIOMES"`) in a speciesgeocodeR analyses with `WwfLoad` [@olson2001, @wwfeco].
```{r, eval = F}
data(lemurs)
wd <- getwd()
wwf <- WwfLoad(wd)

#Ecoregions
outp <- SpGeoCod(lemurs, wwf, areanames = "ECO_NAME")
#Biomes
outp <- SpGeoCod(lemurs, wwf, areanames = "BIOME")
```

##Coexistence Matrix
You can use `CoExClass` to Calculate a coexistence matrix of species given the areas of interest. The rows indicate which percentage of a species occurrences fall in the same area as the species named in the column.
```{r, warning = F, fig.width = 7, fig.height = 7}
data(lemurs)
data(mdg_biomes)

outp <- SpGeoCod(lemurs, mdg_biomes, areanames = "name")
coex <- CoExClass(outp)
plot(coex, plottype = "coexistence")
```
