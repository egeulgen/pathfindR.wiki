For visualization of enriched terms, the function `visualize_terms()` is called by the wrapper function `run_pathfindR()` but it can be used as a stand-alone function as well.

The required inputs are:

- __`result_df`:__ Data frame of enrichment results. Must-have columns for KEGG human pathway diagrams are: "ID" and "Term_Description". Must-have columns for the rest are: "Term_Description", "Up_regulated" and "Down_regulated"
- __`input_processed`:__ input data processed via `input_processing()`, not necessary for visualizations other than KEGG human pathway diagrams.
- __`hsa_KEGG`:__ boolean to indicate whether human KEGG gene sets were used for enrichment analysis or not (default = TRUE)
- __`pin_name_path`:__ Name of the chosen PIN or path/to/PIN.sif. If PIN name, must be one of c("Biogrid", "GeneMania", "IntAct", "KEGG"). If path/to/PIN.sif, the file must comply with the PIN specifications. (default is "Biogrid")

Depending on the argument hsa_KEGG, creates visualization of interactions of genes involved in the list of enriched terms in result_df and saves them in the folder "term_visualizations" under the current working directory.

For `hsa_KEGG == TRUE`, KEGG human pathway diagrams are created (using `pathview`), affected nodes colored by up/down regulation status.

For `hsa_KEGG == FALSE`, interactions of affected genes are determined (via a shortest-path algorithm) and are visualized (colored by change status) using `igraph`.

Example usage:

```r
# Default hsa KEGG visualizations by pathview
visualize_terms(result_df = hsa_KEGG_results, 
                input_processed = input_genes_vector) 

# Graph visualizations of affected genes per enriched term
visualize_terms(result_df = non_KEGG_results,
                hsa_KEGG = FALSE,
                pin_name_path = "IntAct") 
```