All results from speciesgeocodeR can be easily exported.

#Geographic data cleaning

#Point to polygon classification

#Area maps with species richness as shape files

#DESin files
```{r}
#write input files for the Pyrate implementation of the DES model
write.DESin(exp1, file = "Example1_DES_in")

#export the plot as pdf
pdf("DESinplot.pdf")
plot(exp1)
dev.off()
```