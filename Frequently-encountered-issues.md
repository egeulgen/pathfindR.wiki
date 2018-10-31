## 'gene.idtype.bods' not found
When performing `pathfindR` analysis using the KEGG gene set, users frequently encountered the following error during `## Annotating involved genes and visualizing pathways`:
``` r
Error in gene.idtype %in% gene.idtype.bods[[species]] : 
  object 'gene.idtype.bods' not found
```

This is an issue with the package `pathview` that `pathfindR` depends on for KEGG pathway visualization. It might happen because you clear your workspace and the objects used by `pathview` are cleared as well and not reloaded (as this happens on the first time that package is loaded). Two possible solutions:

1- Close R/RStudio and re-open

2- Unload and reload pathview, i.e.:

``` r
detach("package:pathfindR", unload=TRUE)
detach("package:pathview", unload=TRUE)
library(pathfindR) 
```
