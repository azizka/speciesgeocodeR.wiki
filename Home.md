# speciesgeocodeR v2.0-8

An R-package for the preparation for geographic point occurrence data in biogeographic analyses. A major focus is on securing data quality and providing ready to use output for biogeographic software. The main functions include:

* [Point-in-polygon classification](https://github.com/azizka/speciesgeocodeR/wiki/1.-Point-to-polygon-classification-for-historical-biogeography)
* [Species richness maps](https://github.com/azizka/speciesgeocodeR/wiki/2.-Species-Richness-Maps)
* [Range size calculations](https://github.com/azizka/speciesgeocodeR/wiki/3.-Calculate-and-visualize-species-ranges)
* [Automated preliminary conservation assessment](https://github.com/azizka/speciesgeocodeR/wiki/4.-Automated-preliminary-conservation-assessment-(IUCN-criterion-B))
* [Input preparation for the DES model in PyRate](https://github.com/azizka/speciesgeocodeR/wiki/5.-Preparing-input-data-for-the-DES-model)

You can find short instructions for the major functionalities in the Readme, and more detailed information and tutorials on the wiki pages. Detailed documentation for individual functions is available via `?` (e.g. `?SpGeoCod`). For comments, questions and bug reports, please use the issues section or speciesgeocodeR@googlegroups.

The package uses an example data set of Lemur distributions from the Global Biodiversity Information Facility (www.gbif.org). There is also a python version of SpeciesgeocodeR for some functionality of the package. SpeciesgeocodeR is mainly based on functions of the
[ggplot2](https://cran.r-project.org/web/packages/ggplot2/index.html), [raster](https://cran.r-project.org/web/packages/raster/index.html), [rgdal](https://cran.r-project.org/web/packages/rgdal/index.html), [rgeos](https://cran.r-project.org/web/packages/rgeos/index.html) and [sp](https://cran.r-project.org/web/packages/sp/index.html) packages.

##Citation
If you use speciesgeocodeR please cite:

[Töpel M, Zizka A, Calió MF, Scharn R, Silvestro D, Antonelli A (2016) SpeciesGeoCoder: Fast Categorisation of Species Occurrences for Analyses of Biodiversity, Biogeography, Ecology and Evolution. Systematic Biology]( https://doi.org/10.1093/sysbio/syw064).

or

[Zizka A & Antonelli A (2015) speciesgeocodeR: An R package for linking species occurrences, user-defined regions and phylogenetic trees for biogeography, ecology and evolution.](http://biorxiv.org/content/early/2015/11/24/032755)