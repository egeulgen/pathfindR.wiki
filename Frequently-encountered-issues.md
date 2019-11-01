## 'gene.idtype.bods' not found
When performing `pathfindR` analysis using the KEGG gene set, users frequently encountered the following error during `## Annotating involved genes and visualizing terms`:
``` r
Error in gene.idtype %in% gene.idtype.bods[[species]] : 
  object 'gene.idtype.bods' not found
```

This is an issue with the package `pathview` that `pathfindR` depends on for (hsa) KEGG pathway visualization. It might happen because you clear your workspace and the objects used by `pathview` are cleared as well and not reloaded (as this happens on the first time that package is loaded). Two possible solutions:

1- Close R/RStudio and re-open

2- Unload and reload `pathview`. For this:

``` r
detach("package:pathfindR", unload=TRUE)
detach("package:pathview", unload=TRUE)
library(pathfindR) 
```

***

## Error in { : task 1 failed - "cannot open the connection"

The multiple iterations of `run_pathfindR()` are run in parallel using the package `foreach`. This error occurs when the connection to a parallel R session closes due to an error. To determine the exact error during the parallel processes (which is usually due to java installation issues), please perform the active subnetwork search and enrichment steps (as performed within `run_pathfindR()` multiple times in parallel) using the script below:

```r
library(pathfindR)

pin_path <- return_pin_path(pin_name_path = "Biogrid")
processed_data <- input_processing(input = RA_input, 
                                 p_val_threshold = 0.05,
                                 pin_path = pin_path,
                                 convert2alias = TRUE)

###### Active Subnetwork Search - !!! This is most likely where the error occurs!!!
## This will search for active subnetworks, return them as a list and write them under active_snw_search in the current working directory
active_snws <- active_snw_search(processed_data, pin_path, snws_file = "subnetworks", search_method = "GR")

###### Enrichment analysis 
enrichment_res <- enrichment_analyses(snws = active_snws, 
                                      sig_genes_vec = input_processed$GENE,
                                      pin_path = pin_path,
                                      genes_by_term = kegg_genes,
                                      term_descriptions = kegg_descriptions)
```

***

## Did not find any enriched terms!

When performing `pathfindR` analysis, the user may receive the following warning and receive an empty output data frame:

```r
Did not find any enriched terms!
```

This usually happens because the number of significant input genes are low (hard to set a size). Possible solutions to overcome this issue (Be aware that these will possibly increase the number of false positive enriched terms):

1. **Change your input gene p value threshold** If you're supplying the whole list of DE/DM/etc. results (i.e. without filtering), you can change the `p_val_threshold` argument of `run_pathfindR()` (default = 0.05).
1. **Change the `enrichment_threshold`** this argument sets the threshold used when filtering individual iterations' enrichment results (default = 0.05)
1. **Change the `adj_method` argument** `adj_method` specifies the correction method to be used for adjusting p-values of enrichment results (Default: 'bonferroni')
1. **Change one or both of the subnetwork filtering arguments: `score_quan_thr` or `sig_gene_thr`** The first is the quantile threshold for filtering active subnetworks using their scores (default 0.80, i.e. the 80th percentile). The latter argument (`sig_gene_thr`) is the threshold for the minimum proportion of significant genes in a subnetwork (Default = 0.02). Lowering these values will result in less stringent filtering of the active subnetworks, and will therefore result in a higher number of enriched terms (at the possible cost of increasing false positive results).

***
