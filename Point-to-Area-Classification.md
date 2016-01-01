##Standard analysis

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
