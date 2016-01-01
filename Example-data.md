We will use distribution data of Madagascan Lemur species and a simplified version of the WWF biomes of Madagascar as examples in this tutorial. The data are distributed in R data format or as .txt files with the package. Use `data(package = "speciesgeocodeR")` to see all example dataset. Most functions of speciesgeocodeR can accept file paths as arguments. The following lines of code will load the example occurrences and areas, and store them in R objects called "lemurs" and "mdg_poly".

```{r, warning = F}
#occurrences
data(lemurs)

#areas
data(mdg_poly)
```

Additional example data and example scripts can be found in the [Examples folder](https://github.com/azizka/speciesgeocodeR/tree/master/Examples) of this repository.