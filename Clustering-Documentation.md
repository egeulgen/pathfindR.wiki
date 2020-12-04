# Overview
![Clustering Workflow](https://github.com/egeulgen/pathfindR/raw/master/vignettes/term_clustering.png?raw=true" "Clustering Workflow")

As illustrated above, this workflow takes in the resulting data frame of `run_pathfindR()`, calculates the pairwise kappa statistics matrix between the terms, and clusters the enriched terms using these statistics.

By default, the function performs `hierarchical` clustering of the terms using this kappa statistics matrix (defining the distance as `1 - kappa statistic`), automatically determines the optimal number of clusters by maximizing the average silhouette width, and returns a data frame with cluster assignments. (The section labeled `Hierarchical Clustering` in the diagram above.)

Alternatively, the `fuzzy` clustering method (as described in _Huang DW, Sherman BT, Tan Q, et al. The DAVID Gene Functional Classification Tool: a novel biological module-centric algorithm to functionally analyze large gene lists. Genome Biol. 2007;8(9):R183._) can be performed. (The section labeled `Fuzzy Clustering` in the diagram above.) This method allows for an enriched term to be a member of multiple clusters. This is advantageous given that some clusters can also be related to one another.

The function `cluster_enriched_terms()` can be used to cluster the enriched terms.

# `cluster_enriched_terms()`

`cluster_enriched_terms()` takes in the resulting data frame of `run_pathfindR()`, which contains 8 (or 9) columns:

- __ID:__ ID of the enriched term
- __Term_Description:__ Description of the enriched term
- __Fold_Enrichment:__ Fold enrichment value for the enriched term (Calculated using ONLY the input genes)
- __occurrence:__ the number of iterations that the given term was found to enriched over all iterations
- __lowest_p:__ the lowest adjusted p-value of the given term among all iterations
- __highest_p:__ the highest adjusted p-value of the given term among all iterations
- __non_Signif_Snw_Genes (OPTIONAL):__ the non-significant active subnetwork genes, comma-separated
- __Up_regulated:__ the up-regulated genes (as determined by ‘change value' > 0, if the 'change column' was provided) in the input involved in the given term’s gene set, comma-separated. If the change column was not provided, all affected are listed here.
- __Down_regulated:__ the down-regulated genes (as determined by ‘change value' < 0, if the 'change column' was provided) in the input involved in the given term’s gene set, comma-separated

`cluster_enriched_terms()` adds to this data frame 2 new columns:

- __Cluster:__ the cluster to which the enriched term is assigned
- __Status:__ whether the term is the "Representative" term in its cluster or only a "Member"

Running with default settings will result in hierarchical clustering of the enriched terms:

```r
clustered_df <- cluster_enriched_terms(enrichment_res = result_df)
```

To use term descriptions instead of term names (default):

```r
clustered_df <- cluster_enriched_terms(enrichment_res = result_df,
                                       use_description = TRUE)
```

Not to plot the graph diagram of clustering results:

```r
clustered_df <- cluster_enriched_terms(enrichment_res = result_df,
                                       plot_clusters_graph = FALSE)
```

## Hierarchical Clustering

To display the heat map (of the kappa matrix) while performing hierarchical clustering:

```r
clustered_df <- cluster_enriched_terms(enrichment_res = result_df, 
                                       plot_hmap = TRUE)
```

To display the dendrogram and the optimal clusters (TRUE by default):

```r
clustered_df <- cluster_enriched_terms(enrichment_res = result_df,
                                       plot_dend = TRUE)
```

To change agglomeration method (default = "average"):

```r
clustered_df <- cluster_enriched_terms(enrichment_res = result_df,
                                       hclu_method = "centroid",
                                       plot_dend = TRUE)
```

## Heuristic Fuzzy Multiple-linkage Partitioning

For `fuzzy` clustering:

```r
clustered_df <- cluster_enriched_terms(enrichment_res = result_df,
                                       method = "fuzzy")
```

To change the threshold for kappa statistics, defining strong relation (default = 0.35):

```r
clustered_df <- cluster_enriched_terms(enrichment_res = result_df,
                                       method = "fuzzy",
                                       kappa_threshold = 0.5)
```
