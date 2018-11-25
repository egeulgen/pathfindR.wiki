# Overview
![Pathway Clustering Workflow](https://github.com/egeulgen/pathfindR/blob/master/vignettes/pw_clustering.png?raw=true "Pathway Clustering Workflow")

As illustrated above, this workflow takes in the resulting data frame of `run_pathfindR`. It first calculates the pairwise kappa statistics between the terms.

By default, the function performs `hierarchical` clustering of the terms using this kappa statistics matrix (defining the distance as `1 - kappa statistic`), automatically determines the optimal number of clusters by maximizing the average silhouette width and returns a data frame with cluster assignments. (The section labeled `Hierarchical Clustering` in the diagram above.)

Alternatively, the `fuzzy` clustering method (as described in _Huang DW, Sherman BT, Tan Q, et al. The DAVID Gene Functional Classification Tool: a novel biological module-centric algorithm to functionally analyze large gene lists. Genome Biol. 2007;8(9):R183._) can be performed. (The section labeled `Fuzzy Clustering` in the diagram above.)

The function `cluster_pathways` is used for performing this workflow.

# Default Usage for Calculating Pairwise Kappa Statistics Between Given Terms and Clustering the Terms
`cluster_pathways` takes in the resulting data frame of `run_pathfindR`, named below `result_df`, which consists of 8 columns:
- __ID:__ KEGG ID of the enriched pathway
- __Pathway:__ Description of the enriched pathway
- __Fold_Enrichment:__ Fold enrichment value for the enriched pathway
- __occurrence:__ The number of iterations that the given pathway was found to be enriched over all iterations
- __lowest_p:__ the lowest adjusted-p value of the given pathway over all iterations
- __highest_p:__ the highest adjusted-p value of the given pathway over all iterations
- __Up_regulated:__ the up-regulated genes in the input involved in the given pathway, comma-separated
- __Down_regulated:__ the down-regulated genes in the input involved in the given pathway, comma-separated

The functions adds to this data frame 2 new columns:
- __Cluster:__ the cluster to which the pathway is assigned
- __Status:__ whether the pathway is the "Representative" pathway in its cluster or only a "Member"


For `hierarchical` clustering, run with default settings:

```r
clustered_df <- cluster_pathways(result_df)
```

To display the heat map while performing hierarchical clustering:

```r
clustered_df <- cluster_pathways(result_df, plot_hmap = TRUE)
```

To display the dendrogram and the optimal clusters:

```r
RA_clustered <- cluster_pathways(result_df, plot_dend = TRUE)
```
To change agglomeration method (default = "average"):

```r
RA_clustered <- cluster_pathways(result_df, hclu_method = "centroid", plot_dend = TRUE)
```

For `fuzzy` clustering:
```r
cluster_pathways(result_df, method = "fuzzy")
```