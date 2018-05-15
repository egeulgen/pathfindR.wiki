# Overview
![Pathway Clustering Workflow](https://github.com/egeulgen/pathfindR/blob/master/vignettes/pw_clustering.png?raw=true "Pathway Clustering Workflow")

As illustrated above, this workflow takes in the resulting data frame of `run_pathfindR`. It first calculates the pairwise distances between the pathways. Via a shiny app, presented as an HTML document, the hierarchical clustering dendrogram is visualized. In this HTML app, the user can select the agglomeration method and the distance value at which to cut the tree. The dendrogram with the cut-off value marked with a red line is dynamically visualized and the resulting cluster assignments of the pathways along with annotation of representative pathways (chosen by smallest lowest p value) are presented as a table. This table can be saved as a csv file via pressing the button `Get Pathways w\ Cluster Info`.

The function `choose_clusters` is used for performing this workflow.

# Default Usage for Calculating Pairwise Distances Between Given Pathways and Clustering the Pathways
`choose_clusters` takes in the resulting data frame of `run_pathfindR`, `result_df`, which consists of 7 columns:
- __ID:__ KEGG ID of the enriched pathway
- __Pathway:__ Description of the enriched pathway
- __occurrence:__ The number of iterations that the given pathway was found to be enriched over all iterations
- __lowest_p:__ the lowest adjusted-p value of the given pathway over all iterations
- __highest_p:__ the highest adjusted-p value of the given pathway over all iterations
- __Up_regulated:__ the up-regulated genes in the input involved in the given pathway, comma-separated
- __Down_regulated:__ the down-regulated genes in the input involved in the given pathway, comma-separated

```r
choose_clusters(result_df)
```

# Only to Calculate Pairwise Distances Between Given Pathways
The users have the option to only calculate pairwise distances between given pathways, and optionally hierarchically cluster them, using the function `cluster_pathways`. This function takes in the pathway IDs, automatically determining which gene sets they are from (e.g., "KEGG", "BioCarta" or "Reactome").

```r
cluster_pathways(pathway_ids)
## To plot the heat map of pathway clustering
cluster_pathways(pathway_ids, plot_heatmap = TRUE)
## To plot the heat map of pathway clustering and change the agglomeration method (default = "average")
cluster_pathways(pathway_ids, agg_method = "complete", plot_heatmap = TRUE)
```