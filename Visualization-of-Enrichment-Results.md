# Term-Gene Graph

The function `term_gene_graph()` (adapted from the Gene-Concept network visualization by the R package `enrichplot`) can be utilized to visualize which input genes are involved in the enriched terms as a graph. The term-gene graph shows the links between genes and biological terms and allows for the investigation of multiple terms to which significant genes are related. The graph also enables determination of the overlap between the enriched terms by identifying shared and distinct significant term-related genes.

By default, the function visualizes the term-gene graph for the top 10 enriched terms:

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
