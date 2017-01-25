#speciesgeocodeR v2.0 1
An R-package for the preparation for geographic point occurrence data in biogeographic analyses. A major focus is on securing data quality and providing ready to use output for biogeographic software. The main functions include:

* [Automated cleaning of geographic coordinates](https://github.com/azizka/speciesgeocodeR/wiki/1.-Automated-Cleaning-of-Geographic-Data)
* [Point-in-polygon classification](https://github.com/azizka/speciesgeocodeR/wiki/2.-Point-to-polygon-classification-for-historical-biogeography)
* [Species richness maps](https://github.com/azizka/speciesgeocodeR/wiki/3.-Species-Richness-Maps)
* [Range size calculations](https://github.com/azizka/speciesgeocodeR/wiki/4.-Calculate-and-visualize-species-ranges)
* [Input preparation for the DES model in PyRate](https://github.com/azizka/speciesgeocodeR/wiki/5.-Preparing-input-data-for-the-DES-model)

You can find short instructions for the major functionalities in the Readme, and more detailled information and tutorials on the wiki pages. For comments, questions and bug reports, please use the issues section or speciesgeocodeR@googlegroups.
The package uses an example data set of Lemur distributions from the Global Biodiversity Information Facility (www.gbif.org). There is a detailed description of each function available with `?` plus function name (e.g. `?CleanCoordinates`). There is also a python version of SpeciesgeocodeR [@topel2014] for some functionality of the package. SpeciesgeocodeR is mainly based on functions of the
maps [@becker2013], maptools [@bivand2013b], raster [@hijmans2014], rgeos [@bivand2014] and sp [@pebesma2005; @bivand2013] packages.

##Citation
If you use speciesgeocodeR please cite:

[Töpel M, Calió MF, Zizka A, Scharn R, Silvestro D, Antonelli A (2016) SpeciesGeoCoder: Fast Categorisation of Species Occurrences for Analyses of Biodiversity, Biogeography, Ecology and Evolution. Systematic Biology]( https://doi.org/10.1093/sysbio/syw064).

or

Zizka A & Antonelli A (2015) speciesgeocodeR: An R package for linking species occurrences, user-defined regions and phylogenetic trees for biogeography, ecology and evolution.

##References
Becker, Richard A, Allan R Wilks, Ray Brownrigg, and Thomas P Minka. 2013. maps: Draw Geographical
Maps. http://cran.r-project.org/package=maps.

Bivand, Roger S, Edzer Pebesma, and Virgilio Gomez-Rubio. 2013. Applied spatial data analysis with R,
Second edition. Springer.

Bivand, Roger, and Nicholas Lewin-Koh. 2013. maptools: Tools for reading and handling spatial objects.
http://cran.r-project.org/package=maptools.

Bivand, Roger, and Colin Rundel. 2014. rgeos: Interface to Geometry Engine - Open Source (GEOS).
http://cran.r-project.org/package=rgeos.

Hijmans, Robert J. 2014. Raster: Geographic data analysis and modeling. http://cran.r-project.org/package=
raster.

Pebesma, E J, and R S Bivand. 2005. Classes and methods for spatial data in R. http://cran.r-project.org/
doc/Rnews/.