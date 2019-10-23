# Overview
![pathfindR Enrichment Workflow](https://github.com/egeulgen/pathfindR/blob/master/vignettes/pathfindr.png?raw=true "pathfindr Enrichment Workflow")

As illustrated above, `pathfindR` proposes to leverage information from a PIN to identify distinct active subnetworks and then perform pathway enrichment analyses on these subnetworks. Mapping the input genes with the associated p values onto the PIN (after processing the input), active subnetwork search is performed. The resulting active subnetworks are then filtered based on their scores and the number of significant genes they contain. These filtered list of active subnetworks are then used for enrichment analyses, i.e. using the genes in each of the active subnetworks, the significantly enriched terms (pathways/gene sets) are identified. Enriched terms with adjusted p values larger than the given threshold are discarded and the lowest adjusted p value (over all active subnetworks) for each term is kept. This process of `active subnetwork search + enrichment analyses` is repeated for a selected number of iterations, performed in parallel. Over all iterations, the lowest and the highest adjusted-p values, as well as number of occurrences over all iterations are reported for each significantly enriched term in the result data frame. An HTML report containing the results is also provided.

For convenience, we provide  the wrapper function `run_pathfindR()` to be used for the active-subnetwork-oriented enrichment analysis. The input for this function must be a data frame consisting of the following columns: `Gene Symbols`, `Change Values` (optional) and `p values`. 

# Default Parameters
As stated above the wrapper function `run_pathfindR()` requires the `input` to be a data frame of 3 (or 2) columns:
- Gene Symbol: HGNC gene symbols of genes of interest
- Change value: Preferably log-fold-change for the given genes (OPTIONAL).
- P value: (preferably adjusted) p value associated with the test (e.g. differential expression, differential methylation)

Using the gene symbols and the associated p values, pathfindR filters the input data frame (i.e. p <= `p_val_threshold`), identifies and filters active subnetworks, and finally performs enrichment analyses on the filtered subnetworks.

Change values are only used for pathway diagram visualizations (via `pathview`, which normalizes the values between -1 and 1).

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

# Selecting the Active Subnetwork Search Algorithm

In pathfindR, we provided three algorithms that can be used by the user in order to search for active subnetworks. These are: greedy algorithm, simulated annealing and genetic algorithm. All three algorithms have been part of key studies in this domain and are widely used.

The default search method in pathfindR is greedy algorithm with a search depth of 1 and maximum depth of 1. This method stands out with its simplicity and speed. This is also the local subnetwork approach used in the LEAN method proposed by Gwinner et al.<sup>1</sup>. As mentioned in this study, the number of subnetworks to be identified typically increases exponentially with increasing number of genes in the PIN, and the local subnetwork approach enables iterating over each local subnetwork and determining phenotype-related clusters. Greedy algorithm with search depth and maximum depth equal to 2 or more lets the search algorithm look further in the network for another significant gene to add to the cluster.

While determining the depth of greedy algorithm, it should be kept in mind that KEGG, Biogrid, GeneMania and IntAct PINs have characteristic path lengths of 4.69, 3.26, 4.47 and 3.45 respectively. This means that with a depth of 3, the subnetwork to be checked for each seed gene will be too big, the search will take much longer time, and a loss in interpretability is anticipated.

Simulated annealing and genetic algorithms are heuristic methods that do not make any assumptions on the active subnetwork model. They can let insignificant genes between two clusters of significant genes to create a single connected active subnetwork. Thus, these algorithms may result in a large highest scoring active subnetwork while the remaining subnetworks identified become small and therefore uninformative. This tendency towards large subnetworks was attributed to a statistical bias prevalent in many tools <sup>2</sup>.

In pathfindR, we use multiple subnetworks obtained via the chosen active subnetwork search algorithm. We then filter the subnetworks and perform enrichment on the genes of each of these subnetworks separately. The enrichment results are aggregated later on. In this approach, the default greedy algorithm is sufficient and fast. If the user decides to use the single highest scoring active subnetwork for the enrichment process, they are encouraged to consider greedy algorithm with greater depth, simulated annealing or genetic algorithm.

<sup>1</sup> Gwinner F, Boulday G, Vandiedonck C, et al. Network-based analysis of omics data: the LEAN method. Bioinformatics. 2017;33(5):701-709.

<sup>2</sup> Nikolayeva I, Guitart pla O, Schwikowski B. Network module identification-A widespread theoretical bias and best practices. Methods. 2018;132:19-25.
