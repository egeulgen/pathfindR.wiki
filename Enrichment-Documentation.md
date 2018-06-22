# Overview
![pathfindR Enrichment Workflow](https://github.com/egeulgen/pathfindR/blob/master/vignettes/pathfindr.png?raw=true "pathfindr Enrichment Workflow")

As illustrated above, this workflow takes in a data frame of 3 columns: Gene Symbol, log-fold-change and adjusted p value. It then maps these genes onto a protein-protein interaction network and identifies active subnetworks. Using the genes in the active subnetwork, it performs pathway enrichment analysis. The results are returned as a data frame as well as presented in an HTML report.

The wrapper function `run_pathfindR` is used for the active-subnetwork-oriented enrichment workflow.

# Default Parameters
As stated above the wrapper function `run_pathfindR` requires the `input` to be a data frame of 3 columns:
- Gene Symbol: HGNC gene symbols of genes of interest
- Change value: Preferably log-fold-change for the given genes
- Adjusted p value associated with the test (e.g. differential expression, differential methylation)

To run with the default parameters, run the following command:
```r
result <- run_pathfindR(input)
```

By default,
- __`p_val_threshold`:__ The p-value threshold for filtering the `input` data frame is set to 0.05
- __`enrichment_threshold`:__ The threshold used when filtering the individual pathway enrichment results is set to 0.05
- __`adj_method`:__ The correction method to be used for adjusting p-values of pathway enrichment results is set to "bonferroni" 
- __`search_method`:__ The algorithm to use when performing active subnetwork search is set to "GR".
- __`iterations`:__ The number of iterations for active subnetwork search and enrichment analyses is set to 10.
- __`pin_name_path`:__ The PIN to be used for active subnetwork search is set to "Biogrid".
- __`score_thr`:__ The score threshold for filtering active subnetworks is set to 3.
- __`sig_gene_thr`:__ The minimum number of significant genes for filtering active subnetworks is set to 2.
- __`gene_sets`:__ The gene sets to be used for enrichment analysis is set to "KEGG".
- __`list_active_snw_genes`:__ Boolean value indicating whether or not to report the non-DEG active subnetwork genes in the column `non_DEG_Active_Snw_Genes`. Defaults to `FALSE`.
- __`bubble`:__ boolean value. If TRUE, a bubble chart displaying the enrichment results is plotted. (default = TRUE)

# Specifying the output directory
By default, the result HTML files (and intermediate files) are saved in "pathfindR_results" under the current working directory. The user can specify the output directory by changing the argument `output_dir`:
```r
result <- run_pathfindR(input, output = "new_directory")
```
# Specifying the number of processes explicitly
The function `run_pathfindR` determines the number processes the number of processes used by foreach automatically but this can be specified explicitly as well using the parameter `n_processes`:
```r
result <- run_pathfindR(input, n_processes = 2)
```

# Changing the Gene Sets Used for Enrichment Analysis
The gene sets to be used for enrichment analysis can be specified using the parameter `gene_sets`. Available gene sets are "KEGG", "Reactome", "BioCarta", "GO-BP", "GO-CC" and "GO-MF". If any option other than "KEGG" is chosen, visualization of pathways are not performed.
```r
result <- run_pathfindR(input, gene_sets = "BioCarta")
```

# Changing The Protein-protein Interaction Network Used for Active Subnetwork Search
The PIN to be used for active subnetwork search can be specified using the parameter `pin_name_path`. The PIN can be one of "Biogrid", "GeneMania", "IntAct" or "KEGG" or a user-defined SIF file (must provide "path/to/PIN.sif"). If "path/to/PIN.sif", the file must comply with the SIF specifications.
```r
result <- run_pathfindR(input, pin_name_path = "GeneMania")
result <- run_pathfindR(input, pin_name_path = "path\to\my\SIF\file")
```

# Reporting the non-DEG active subnetwork genes
By default, the argument `list_active_snw_genes` is set to `FALSE`. If `list_active_snw_genes` is set to `TRUE`, `run_pathfindR` reports the non-DEG active subnetwork genes in the output data frame within the column `non_DEG_Active_Snw_Genes`.

```r
result <- run_pathfindR(input, list_active_snw_genes = TRUE)
```

# Using the Greedy Active Subnetwork Search
As stated above the default value of `search_method` in `run_pathfindR` is "GR".

To change the maximum depth, change `grMaxDepth` (default = 1). Set this to 0 for no limit:
```r
result <- run_pathfindR(input, grMaxDepth = 0)
```

To change the search depth, change `grSearchDepth` (default = 1):
```r
result <- run_pathfindR(input, grSearchDepth = 2)
```

To change the overlap threshold for results of greedy search, change `grOverlap` (default = 0.5):
```r
result <- run_pathfindR(input, grOverlap = 0.6)
```

To change the number of subnetworks to be presented in the results by greedy search, change `grSubNum` (default = 1000):
```r
result <- run_pathfindR(input, grSubNum = 1500)
```

# Using the Simulated Annealing Active Subnetwork Search
To run using the Simulated Annealing Active Subnetwork Search (SA) with the default parameters, run the following command:
```r
result <- run_pathfindR(input, search_method = "SA")
```

To initialize the candidate solution with all positive nodes, change `use_all_positives` (default = FALSE):
```r
result <- run_pathfindR(input, search_method = "SA", use_all_positives = TRUE)
```

To change the initial (`saTemp0`, default = 1.0) and final (`saTemp1`, default = 0.01) temperatures:
```r
result <- run_pathfindR(input, search_method = "SA", = 2.0, saTemp1 = 0.02)
```

To change the iteration number of each SA run (`saIter`, default = 10000):
```r
result <- run_pathfindR(input, search_method = "SA", saIter = 5000)
```

# Using the Genetic Algorithm Active Subnetwork Search
Because "GA" is time-exhaustive, if it is chosen, `iterations` gets set to 1.

To run using the Genetic Algorithm Active Subnetwork Search (GA) with the default parameters, run the following command:
```r
result <- run_pathfindR(input, search_method = "GA")
```

To add an individual with all positive nodes, change `use_all_positives` (default = FALSE):
```r
result <- run_pathfindR(input, search_method = "GA", use_all_positives = TRUE)
```

To change the population size, change `gaPop` (default = 400):
```r
result <- run_pathfindR(input, search_method = "GA", gaPop = 250)
```

To change the iteration number of the GA run, change `gaIter` (default = 10000):
```r
result <- run_pathfindR(input, search_method = "GA", gaIter = 5000)
```

To change the number of threads used in GA, change `gaThread` (default = 5):
```r
result <- run_pathfindR(input, search_method = "GA", gaThread = 2)
```

To turn on and set the mutation rate, change `gaMut` (default = 0)
```r
result <- run_pathfindR(input, search_method = "GA", gaMut = 0.05)
```
