SpeciesgeocodeR is an R-package for the exploration, cleaning and preparation of large scale species distribution data for biogeographic and macro-evolutionary analyses. The package provides functions for the automated cleaning of coordinates, the fast and reproducible classification of point occurrences to geographic areas (including elevation and minimum occurrence thresholds) with an export of the results in nexus or BioGeoBEARS format, as well functions to explore the occurrence data to facilitate data-cleaning and interpretation. This includes automated summary statistics as well as maps and the calculation and visualization of coexistence matrices, species richness patterns and species ranges. The package is designed to be user-friendly: formative output can be calculated directly from text files with on single command. SpeciesgeocodeR has particularly been tested for global scale data sets.

This tutorial provides instructions for the major functionality of the package using an example data set of Lemur distributions from the Global Biodiversity Information Facility (www.gbif.org). There is a detailed description of each function available with `?` plus function name (e.g. `?GeoClean`). If you have no experience with R you might want to have a look at Crawley [-@crawley2012]. Alternatively you can use the python version of SpeciesgeocodeR [@topel2014] for some functionality of the package. SpeciesgeocodeR is mainly based on functions of the
maps [@becker2013], maptools [@bivand2013b], raster [@hijmans2014], rgeos [@bivand2014] and sp [@pebesma2005; @bivand2013] packages. Please ask questions questions and report bugs to speciesgeocodeR@googlegroups.  
  
  
##Features of the package

  * [Automated Cleaning of Geographic Data](https://github.com/azizka/speciesgeocodeR/wiki/Automated-Cleaning-of-Geographic-Data)
  * [Classification of Point Occurrences to Geographic Areas](https://github.com/azizka/speciesgeocodeR/wiki/Point-to-Area-Classification) for [Large Datasets](https://github.com/azizka/speciesgeocodeR/wiki/Handling-Large-Datasets)
  * Inclusion of [multiple elevation thresholds and a minimum occurrence threshold](https://github.com/azizka/speciesgeocodeR/wiki/Point-to-Area-Classification)
  * [Output as nexus or in the right format for BioGeoBEARS, BayArea and DES](https://github.com/azizka/speciesgeocodeR/wiki/Outputs-%28Stats,-Maps,-Nexus,-BioGeoBEARS,-BayArea,-DES%29)
  * [Summary statistics and -maps](https://github.com/azizka/speciesgeocodeR/wiki/Outputs-%28Stats,-Maps,-Nexus,-BioGeoBEARS,-BayArea,-DES%29)
  * [Easy-to-use wrapper function](https://github.com/azizka/speciesgeocodeR/wiki/Point-to-Area-Classification)
  * [Coexistence matrix calculation](https://github.com/azizka/speciesgeocodeR/wiki/Point-to-Area-Classification)
  * [Species Richness Maps](https://github.com/azizka/speciesgeocodeR/wiki/Species-Richness-Maps)
  * [Batch calculation of species ranges and range sizes](https://github.com/azizka/speciesgeocodeR/wiki/Species-Range-Sizes)


##Citation

##References
