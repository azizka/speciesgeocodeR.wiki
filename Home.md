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
If you use speciesgeocodeR please cite:

Zizka A & Antonelli A (2015) speciesgeocodeR: An R package for linking species occurrences, user-defined regions and phylogenetic trees for biogeography, ecology and evolution. bioRxiv. doi: http://dx.doi.org/10.1101/032755.

Töpel M, Calió MF, Zizka A, Scharn R, Silvestro D, Antonelli A (2014) SpeciesGeoCoder: Fast categorisation of species occurrences for analyses of biodiversity, biogeography, ecology and evolution. bioRxiv. doi: http://dx.doi.org/10.1101/009274.

##References
Becker, Richard A, Allan R Wilks, Ray Brownrigg, and Thomas P Minka. 2013. maps: Draw Geographical
Maps. http://cran.r-project.org/package=maps.

Bivand, Roger S, Edzer Pebesma, and Virgilio Gomez-Rubio. 2013. Applied spatial data analysis with R,
Second edition. Springer.

Bivand, Roger, and Nicholas Lewin-Koh. 2013. maptools: Tools for reading and handling spatial objects.
http://cran.r-project.org/package=maptools.

Bivand, Roger, and Colin Rundel. 2014. rgeos: Interface to Geometry Engine - Open Source (GEOS).
http://cran.r-project.org/package=rgeos.

Crawley, M J. 2012. The R book. John Wiley; Sons.

Hijmans, Robert J. 2014. Raster: Geographic data analysis and modeling. http://cran.r-project.org/package=
raster.

Olson, D M, E Dinerstein, E D Wikramanayake, N.l D Burgess, G V N Powell, E C Underwood, J A D’amico,
et al. 2001. “Terrestrial Ecoregions of the World: A New Map of Life on Earth.” BioScience 51 (11): 933–38.

Pebesma, E J, and R S Bivand. 2005. Classes and methods for spatial data in R. http://cran.r-project.org/
doc/Rnews/.

WWF. 2014. “WWF terrestrial ecoregions:” worldwildlife.org/publications/terrestrial-ecoregions-of-the-world.