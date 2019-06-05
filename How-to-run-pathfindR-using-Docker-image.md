(in terminal) Pull the `pathfindR` image you require (`latest` was chosen here):

```bash
docker pull egeulgen/pathfindr:latest
```

(in terminal) Start a container (using the -v argument tells Docker which local directory to map to the directory inside the container):
```bash
local_dir=/path/to/local/directory/ #local directory
container_dir=/path/to/dir/in/container/ #directory inside the container

docker run -it --rm -v $local_dir:$container_dir egeulgen/pathfindr:latest
```

This will open the container with an R prompt.

(in R prompt) Finally, run your R script. For example:
```r
setwd("/path/to/dir/in/container/")

library(pathfindR)

res <- run_pathfindR(RA_input)
saveRDS(res, "pathfindR_result.RDS")

h_clusters <- cluster_pathways(res)
saveRDS(h_clusters, "h_clusters.RDS")

f_clusters <- cluster_pathways(res, method = "fuzzy")
saveRDS(f_clusters, "f_clusters.RDS")
```