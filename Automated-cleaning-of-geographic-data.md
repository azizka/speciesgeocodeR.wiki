The `GeoClean` function can be used to check geographic occurrence data for coordinate integrity and to flag potential problems that are known to occur with data from public databases. Load the data from a .txt file with three obligatory columns, named "identifier" (species name), "XCOOR" (decimal longitude) and "YCOOR" (decimal latitude) and an optional "country"" column (ISO2 or ISO3 code) for more complex tests. For example

```{r, warning = F, echo = F}
library(speciesgeocodeR)
data(lemurs_test)
#Example for occurrence input file
head(lemurs_test)
```
  
We will test the function on the lemurs_test dataset, which deliberately includes problematic coordinates. We will first perform some simple test for coordinate validity. Each argument of `GeoClean` represents one test, see `?GeoClean` for details.

```{r, warning = F, fig.width = 7, fig.height = 4}
data(lemurs_test)

#A vector, FALSE if one of the test failed
tt <- GeoClean(lemurs_test, isna = TRUE, isnumeric = TRUE, 
               coordinatevalidity = TRUE, containszero = TRUE, 
               zerozero = TRUE, zerozerothresh = 1, 
               latequallong = TRUE)

#Alternatively a data.frame with results from each test; outp = "detailed"
tt.long <- GeoClean(lemurs_test, isna = TRUE, isnumeric = TRUE, 
                    coordinatevalidity = TRUE, containszero = TRUE, 
                    zerozero = TRUE, zerozerothresh = 1,
                    latequallong = TRUE, outp = "detailed")

#Or a data.frame containing only unproblematic records; outp = "cleaned"
simple.clean <- GeoClean(lemurs_test, isna = TRUE, isnumeric = TRUE,
                         coordinatevalidity = TRUE, containszero = TRUE, 
                         zerozero = TRUE, zerozerothresh = 1, 
                         latequallong = TRUE, outp = "cleaned")
```
  
If the coordinates are all valid, more complex tests can be performed. For example, if points fall within the country indicated in the country column, if the points have been assigned to country centroid or the country capital, or if the points have been assigned to the GBIF headquarters.

```{r, warning = F, fig.width = 7, fig.height = 4}
library(maptools)

data(countryref)
data(wrld_simpl)

complex.clean <- GeoClean(simple.clean, capitalcoords = TRUE, countrycheck = TRUE, 
                          polygons = wrld_simpl, GBIFhead = TRUE, countrycentroid = TRUE,
                          referencecountries = countryref, capthresh = 0.5, 
                          contthresh = 0.5, outp = "cleaned")

map("world", col = "grey")
points(lemurs_test$XCOOR, lemurs_test$YCOOR, col = "darkred", pch = 20, cex = .7)
points(simple.clean$XCOOR, simple.clean$YCOOR, col = "darkblue", pch = 20, cex = .7)
points(complex.clean$XCOOR, complex.clean$YCOOR, col = "darkgreen", pch = 20, cex = .7)
````
  