For visualization of pathways, the function `visualize_pws` is called by the wrapper function `run_pathfindR` but it can be used as a stand-alone function as well.

The required inputs are:

- __`result_df`:__ Data frame of enrichment results. Must-have columns are: "ID" and "Pathway"
- __`input_processed`:__ input data processed via `input_processing`, not necessary for visualizations other than KEGG human pathway diagrams
- __`gene_sets`:__ the gene sets used for enrichment analysis. Possible gene sets are KEGG, Reactome, BioCarta, GO-All, GO-BP, GO-CC, GO-MF or Custom (Default = "KEGG")
- __`pin_name_path`:__ Name of the chosen PIN or path/to/PIN.sif. If PIN name, must be one of "Biogrid", "GeneMania", "IntAct", and "KEGG" Defaults to Biogrid

Depending on `gene_sets`, the function `visualize_pws` creates visualization of interactions of genes involved in the list of pathways in `result_df` and saves them in the folder "pathway_visualizations" under the current working directory.
For `gene_sets == "KEGG"`, KEGG human pathway diagrams are created (using `pathview`), affected nodes colored by up/down regulation status.
For other `gene_sets`, interactions of affected genes are determined (via a shortest-path algorithm) and are visualized (colored by change status) using `igraph`.

Example usage:
```r
visualize_pws(result_df, input_processed) # Default hsa KEGG visualizations by pathview
visualize_pws(result_df, gene_sets = "GO-BP", pin_name_path = "IntAct") # igraph visualizations of affected genes per pathway
```