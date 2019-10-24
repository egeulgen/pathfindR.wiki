The function `calculate_scores` can be used to calculate the pathway scores per sample. This allows the user to individually examine the scores and infer whether a pathway is activated or repressed in a given sample.

For a set of pathways <img src="https://latex.codecogs.com/gif.latex?\inline&space;P&space;=&space;\{P_1,&space;P_2,&space;...&space;,&space;P_n\}" title="P = \{P_1, P_2, ... , P_n\}" />, where each <img src="https://latex.codecogs.com/gif.latex?\inline&space;P_i" title="P_i" /> contains a set of genes, i.e. <img src="https://latex.codecogs.com/gif.latex?\inline&space;P_i&space;=&space;\{g_1,&space;g_2,&space;...,&space;g_k\}" title="P_i = \{g_1, g_2, ..., g_k\}" />, the pathway score matrix _PS_ is defined as:

<img src="https://latex.codecogs.com/gif.latex?\inline&space;PS_{p,s}&space;=&space;\frac{1}{k}&space;\sum_{g&space;\in&space;P_p}&space;GS_{g,s}" title="PS_{p,s} = \frac{1}{k} \sum_{g \in P_p} GS_{g,s}" /> for each pathway _p_ and for each sample _s_.

_GS_ is the gene score per sample matrix and is defined as:

<img src="https://latex.codecogs.com/gif.latex?\inline&space;GS_{g,s}&space;=&space;(EM_{g,s}&space;-&space;\bar{x}_g)&space;/&space;s_g" title="GS_{g,s} = (EM_{g,s} - \bar{x}_g) / s_g" /> 

where _EM_ is the expression matrix (columns are samples, rows are genes), <img src="https://latex.codecogs.com/gif.latex?\inline&space;\bar{x}_g" title="\bar{x}_g" /> is the mean expression value of the gene and <img src="https://latex.codecogs.com/gif.latex?\inline&space;s_g" title="s_g" /> is the standard deviaton of the expression values for the gene.

![Agglomerated Scores for all Enriched Terms per Sample](https://github.com/egeulgen/pathfindR/blob/master/vignettes/score_hmap.png?raw=true "Scoring per Sample")

Basic usage:
```r
score_matrix <- calculate_scores(enrichment_table, expression_mat)
```

If a vector of cases are provided, the heat map is faceted by cases and controls:
```r
## Vector of "Case" IDs
case_vec <- c("Case1", "Case2", "Case3", "Case4", 
           "Case5", "Case6", "Case7", "Case8")

## Calculate pathway scores and plot heat map split by cases and controls
score_matrix <- calculate_scores(enrichment_table = result,
                                 exp_mat = expression_mat,
                                 cases = case_vec)
```

If you wish not to plot the heat map:

```r
score_matrix <- calculate_scores(enrichment_table = result,
                                 exp_mat = expression_mat, 
                                 plot_hmap = FALSE)
```


If you wish to use term descriptions (instead of names by default):

```r
score_matrix <- calculate_scores(enrichment_table = result,
                                 exp_mat = expression_mat,
                                 use_description = TRUE)
```
