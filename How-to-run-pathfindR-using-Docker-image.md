(in terminal) Pull the `pathfindR` image you require (`latest` was chosen here):

```bash
docker pull egeulgen/pathfindr:latest
```

(in terminal) Start a container (using the -v argument tells Docker which local directory to map to the directory inside the container):
```bash
export local_dir=/path/to/local/directory/ #local directory
export container_dir=/path/to/dir/in/container/ #directory inside the container

docker run -it --rm -v $local_dir:$container_dir egeulgen/pathfindr:latest
```

This will open the container with an R prompt.

(in the opened R prompt) Finally, run your R script. For example:
```r
setwd("/path/to/dir/in/container/")

library(pathfindR)

result <- run_pathfindR(input = input_df)
saveRDS(result, "pathfindR_result.RDS")

# hierarchical clustering of enriched terms (default)
h_clusters <- cluster_enriched_terms(enrichment_res = result)
saveRDS(h_clusters, "h_clusters.RDS")

# fuzzy clustering of enriched terms
f_clusters <- cluster_enriched_terms(res, method = "fuzzy")
saveRDS(f_clusters, "f_clusters.RDS")
```