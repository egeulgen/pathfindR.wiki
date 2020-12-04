# Bubble Chart of Enrichment Results

`enrichment_chart` generates a bubble chart. The x-axis corresponds to fold enrichment values, while the y-axis indicates the enriched terms. The size of the bubble indicates the number of significant genes in the given enriched term. Color indicates the -log10(lowest-p) value. The closer the color is to red, the more significant the enrichment is.

```r
enrichment_chart(RA_output)
```

![Enrichment Chart example](https://github.com/egeulgen/pathfindR/blob/master/vignettes/man_enrichment_chart.png)

By default, the bubble chart is generated for the top 10 terms. This can be controlled by the `top_terms` argument:

```r
## change top_terms
enrichment_chart(RA_output, top_terms = 3)

## set null for displaying all terms
enrichment_chart(RA_output, top_terms = NULL)
```

If the enrichment results were clustered, setting `plot_by_cluster == TRUE` will result in the enriched terms to be grouped by clusters:

```r
enrichment_chart(RA_clustered, plot_by_cluster = TRUE)
```

See `?enrichment_chart` for more details.

# Term-Gene Heatmap

`term_gene_heatmap()` is used to create a heatmap where rows are enriched terms, and columns are the involved input genes. This heatmap allows visual identification of the input genes involved in the enriched terms and the common or distinct genes between different terms. 

```r
term_gene_heatmap(RA_output)
```

By default, the heatmap is generated for the top 10 terms. This can be controlled by the `num_terms` argument:

```r
term_gene_heatmap(RA_output, num_terms = 3)

## set null for displaying all terms
term_gene_heatmap(RA_output, num_terms = NULL)
```

By default, the term ids are used. For using full descriptions, set `use_description = TRUE`

```r
term_gene_heatmap(RA_output, use_description = TRUE)
```

If the input data frame (same as in `run_pathfindR()`) is supplied, the tile colors indicate the change values:

```r
term_gene_heatmap(RA_output, RA_input)
```

![Term-gene heatmap example](https://github.com/egeulgen/pathfindR/blob/master/vignettes/hmap.png)


See `?term_gene_heatmap` for more details.

# Term-Gene Graph

The function `term_gene_graph()` (adapted from the Gene-Concept network visualization by the R package `enrichplot`) can be utilized to visualize which input genes are involved in the enriched terms as a graph. The term-gene graph shows the links between genes and biological terms and allows for the investigation of multiple terms to which significant genes are related. The graph also enables the determination of the overlap between the enriched terms by identifying shared and distinct significant term-related genes.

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

# UpSet Plot of Enriched Terms

UpSet plots are plots of the intersections of sets as a matrix. `UpSet_plot()` creates a ggplot object of an UpSet plot where the x-axis is the UpSet plot of intersections of enriched terms and the main plot is a bar plot of the number of genes in the corresponding intersections (default).

```{r upset1}
UpSet_plot(RA_output)
```

Again, you may change the number of top terms plotted via `num_terms` (default = 10):

```{r upset2}
UpSet_plot(RA_output, num_terms = 25)
```

Again, to plot using full term names (instead of IDs which is the default), set `use_description = TRUE`:

```r
UpSet_plot(RA_output, use_description = TRUE)
```

If `genes_df` is provided, then the main plot displays the boxplots of change values of the genes within the corresponding intersections:

```r
UpSet_plot(RA_output, RA_input, use_description = TRUE)
```

![UpSet plot example](https://github.com/egeulgen/pathfindR/blob/master/vignettes/upset.png)


See `?UpSet_plot` for more details.
