SpeciesgeocodeR can use different input formats. See the [Point to Area Classification page ](https://github.com/azizka/speciesgeocodeR/wiki/Point-to-Area-Classification) on how to run an analysis and for additional options.
  
###1. Occurrences as `data.frame`, areas as `spatialPolygons`  
The data.frame of species occurrences needs three columns named "identifier" (species name, each line one occurrence), "XCOOR" (decimal longitude) and "YCOOR" (decimal latitude). Each row is one occurrence. For the area input you need to indicate the column with the names of single polygons by the `areanames` argument. Find the respective column using the `head` function.
```{r, warning = F}
data(lemurs)
data(mdg_biomes)

head(mdg_biomes@data)
outp <- SpGeoCod(lemurs, mdg_biomes, areanames = "name")
```
  

###2. Occurrences as .txt and areas as .shp  
Provide occurrences as .txt file and areas as a .shp file in the working directory. The .txt file needs three columns named "identifier" (species name, each line one occurrence), "XCOOR" (decimal longitude) and "YCOOR" (decimal latitude). You can use any shape file, but you need to indicate the name of the column naming the polygons via the `areanames` argument.

```{r, warning = F}
outp <- SpGeoCod(system.file("extdata","lemurs.txt", package = "speciesgeocodeR"),
                 system.file("extdata","mdg_biomes_simple.shp", package = "speciesgeocodeR"), 
                 areanames = "name")
```

###3. Occurrences and areas as .txt files  
Provide occurrences and areas as .txt files in the working directory. The species occurrence file needs three obligatory columns named "identifier" (species name), "XCOOR" (decimal longitude) and "YCOOR" (decimal latitude) for the occurrence file. The area file can be provided in a similar style: "identifier" (polygon name, each line is one vertex), "XCOOR" (decimal longitude) and "YCOOR" (decimal latitude). To load your data from text files replace the "system.file("extdata","lemurs.txt", package = "speciesgeocodeR")" or "system.file("extdata","mdg_biomes_simple.txt", package = "speciesgeocodeR")" in the next examples by the path to your input files.

```{r, warning = F, echo = -c(1,2,4,5,7)}
library(speciesgeocodeR)
occ <- read.table(system.file("extdata","lemurs.txt", package = "speciesgeocodeR"), row.names = NULL)
#Example for occurrence input file
head(occ)
pol <- read.table(system.file("extdata","mdg_biomes_simple.txt", package = "speciesgeocodeR"))
#Example for area input file
head(pol)

outp <- SpGeoCod(system.file("extdata","lemurs.txt", package = "speciesgeocodeR"),
                 system.file("extdata","mdg_biomes_simple.txt", package = "speciesgeocodeR"))
```

###4. Occurrences from GBIF
Use GBIF occurrence data by indicating species names as input. In this case occurrence data will automatically be downloaded from GBIF and plug in directly into the analyses (**This will download data from the Internet**). Coordinates cleaning can be included via the "cleaning"" argument.

```{r, eval = F}
data(mdg_biomes)
outp <- SpGeoCod(c("Indri indri", "Lemur catta" ), mdg_biomes, areanames = "name")
```
  