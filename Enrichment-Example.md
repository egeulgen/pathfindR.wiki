# Overview
![pathfindR Enrichment Workflow](https://github.com/egeulgen/pathfindR/blob/master/vignettes/pathfindr.png?raw=true "pathfindr Enrichment Workflow")

As illustrated above this function takes in a data frame of 3 columns: Gene Symbol, log-fold-change and adjusted p value. It then maps these genes onto a protein-protein interaction network and identifies active subnetworks. Using the genes in the active subnetwork, it performs pathway enrichment analysis. The results are returned as a data frame as well as presented in an HTML report.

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
- __`search_method`:__ The algorithm to use when performing active subnetwork search is set to "GR". Options are greedy search ("GR"), simulated annealing ("SA") or genetic algorithm ("GA").
- __`grMaxDepth`:__ The maximum depth in greedy search is set to 1.
- __`grSearchDepth`:__ The search depth in greedy search is set to 1.
- __`grOverlap`:__ The overlap threshold for results of greedy search is set to 0.5.
- __`grSubNum`:__ The number of subnetworks to be presented in the results by greedy search is set to 1000.
- __`iterations`:__ The number of iterations for active subnetwork search and enrichment analyses is set to 10.
- __`pin_name_path`:__ The PIN to be used for active subnetwork search is set to "Biogrid". The PIN can be one of "Biogrid", "GeneMania", "IntAct" or "KEGG" or a user-defined SIF file (must provide "path/to/PIN.sif").If "path/to/PIN.sif", the file must comply with the PIN specifications.
- __`score_thr`:__ The score threshold for filtering active subnetworks is set to 3.
- __`sig_gene_thr`:__ The minimum number of significant genes for filtering active subnetworks is set to 2.
- __`gene_sets`:__ The gene sets to be used for enrichment analysis is set to "KEGG". Available gene sets are "KEGG", "Reactome", "BioCarta", "GO-BP", "GO-CC" and "GO-MF".

# Using the Simulated Annealing Active Subnetwork Search