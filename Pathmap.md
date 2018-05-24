The function `pathmap` is called by the wrapper function `run_pathfindR` but it can be used as a stand-alone function as well.

The required inputs are:

- __`pw_table`:__ Data frame of enrichment results. Must-have columns are: "ID" and "Pathway"
- __`gene_data`:__ Single column data frame containing change values (e.g.log(fold change) values) for significant genes. Row names are gene symbols.

The function returns the input data frame with genes involved in each pathway. Added columns are: "Up_regulated" and "Down_regulated", the up- and down-regulated genes, respectively. The function also creates visualizations of the pathways with the package `pathview` and saves them in the folder "pathway_maps" under the current working directory.

Example usage:
```r
pw_table_with_DEGs <- pathmap(pw_table, gene_data)
```
