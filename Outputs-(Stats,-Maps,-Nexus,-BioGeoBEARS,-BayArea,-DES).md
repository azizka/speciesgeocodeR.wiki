SpeciesgeocodeR can provide the species to area classification in various formats used in phylogenetic analyses. The `WriteOut` function provides a generic way to write results to the working directory. The type of output can be specified via the `writetype` argument. See `?WriteOut` for details. All results can be written out with `writetype = 'all'`.

##Summary tables
Summary tables of species occurrences in tab-delimited text format can be written out using `writetype = "statistics"`

```{r, warning = F, fig.width = 7, fig.height = 6}
WriteOut(outp, writetype = "statistics")
```

##Summary graphs ans maps
Graphs visualizing the species occurrence per area (for all species and areas) and maps showing species occurrences can be written out as .pdf files using `writetype = "graphs"`. Maps with occurrence for each polygon and species can be written out with `writetype = "maps"`

```{r, warning = F, fig.width = 7, fig.height = 6}
WriteOut(outp, writetype = "graphs")
WriteOut(outp, writetype = "maps")
```

##Nexus file
The area classification of species can be written to a file in nexus trait format, which can be used by phylogenetic software (e.g. mesquite).
```{r, warning = F, fig.width = 7, fig.height = 6}
WriteOut(outp, writetype = "nexus")
```

##BioGeoBEARS
The species area classification can be written out in the format of the geography input for a BioGeoBEARS analysis. Alternatively the `Spgc2BioGeoBEARS` function returns a R object in the BioGeoBEARS input format from an spgeoOUT object.

```{r, warning = F, fig.width = 7, fig.height = 6}
WriteOut(outp, writetype = "BioGeoBEARS")
bgb <- Spgc2BioGeoBEARS(outp)
head(bgb)
```

##BayArea
Coming soon

##DES (Dispersal-Extinction-Sampling)
Coming soon
