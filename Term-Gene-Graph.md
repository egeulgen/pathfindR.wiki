# Term-Gene Graph

The function `term_gene_graph` (adapted from the Gene-Concept network visualization by the R package `enrichplot`) can be utilized to visualize which genes are involved in the enriched terms. The function creates the term-gene graph which shows the connections between genes and biological terms (enriched pathways or gene sets). This allows for the investigation of multiple terms to which significant genes are related. The graph also enables determination of the degree of overlap between the enriched terms by identifying shared and/or distinct significant genes.

By default, the function visualizes the term-gene graph for the top 10 enriched pathways:

```r
term_gene_graph(output_df)
```

To plot all of the enriched terms in a data frame, set `num_terms = NULL` (not advised due to cluttered visualization):
```r
term_gene_graph(output_df, num_terms = NULL)
```

To plot using full term names (instead of IDs which is the default), set `use_description = TRUE`:
```r
term_gene_graph(output_df, num_terms = 3, use_description = TRUE)
```

![Term-gene graph example](https://github.com/egeulgen/pathfindR/blob/master/vignettes/term_gene.png)

By default the node sizes are plotted proportional to the number of genes a term contains (`num_DEGs`). To adjust node sizes using the -log<sub>10</sub>(lowest p values), set `node_size = p_val`:

```r
term_gene_graph(output_df, num_terms = 3, node_size = "p_val")
```

See `?term_gene_graph` for more details
