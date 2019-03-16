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

## Did not find any enriched pathways!

When performing `pathfindR` analysis, the user may receive the following warning and receive an empty output data frame:

```r
Did not find any enriched pathways!
```

This usually happens because the number of significant input genes are low (hard to set a size). Possible solutions to overcome this issue (Be aware that these will possibly increase the number of false positive pathways):

1. **Change your input gene p value threshold** If you're supplying the whole list of DE/DM/etc. results (i.e. without filtering), you can change the `p_val_threshold` argument of `run_pathfindR` (default = 0.05).
1. **Change the `enrichment_threshold`** this argument sets the threshold used when filtering individual iterations' pathway enrichment results (default = 0.05)
1. **Change the `adj_method` argument** `adj_method` specifies the correction method to be used for adjusting p-values of pathway enrichment results (Default: 'bonferroni')
1. **Change one or both of the subnetwork filtering arguments: `score_quan_thr` or `sig_gene_thr`** The first is the quantile threshold for filtering active subnetworks using their scores (default 0.80, i.e. the 80th percentile). The latter argument (`sig_gene_thr`) is the threshold for minimum number of significant genes in a subnetwork (Default = 10). Lowering these values will result in less stringent filtering of the active subnetworks, and will therefore result in a higher number of enriched pathways.
