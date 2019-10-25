The function `calculate_scores()` can be used to calculate the aggregated term scores per sample. For instance, this may allow the user to individually examine the scores and infer whether a biological process (designated by the term) is activated or repressed in a given sample.

# Conceptual Background

For an experiment matrix (containing expression, methylation, etc. values), the rows of which are genes and the columns of which are samples, we denote:

- <img src="https://latex.codecogs.com/gif.latex?G%20%3D%20E_%7Bi.%7D" title="G = E_{i.}"> as the set of all genes in the experiment (i.e. <img src="https://latex.codecogs.com/gif.latex?G%20%3D%20%5C%7Bg_1%2C%20g_2%2C%20...%2C%20g_m%5C%7D" title="G = \{g_1, g_2, ..., g_m\}">)
- <img src="https://latex.codecogs.com/gif.latex?S%20%3D%20E_%7B.j%7D" title="S = E_{.j}"> as the set of all samples in the experiment (i.e. <img src="https://latex.codecogs.com/gif.latex?S%20%3D%20%5C%7Bs_1%2C%20s_2%2C%20...%2C%20s_n%5C%7D" title="S = \{s_1, s_2, ..., s_n\}">)

We therefore denote the experiment matrix as <img src="https://latex.codecogs.com/gif.latex?E" title="E">, a matrix of size <img src="https://latex.codecogs.com/gif.latex?m%20%5Ctimes%20n" title="m \times n">. 

Next, we define the gene score matrix <img src="https://latex.codecogs.com/gif.latex?GS" title="GS"> (also a matrix of size <img src="https://latex.codecogs.com/gif.latex?m%20%5Ctimes%20n" title="m \times n">) as:

<img src="https://latex.codecogs.com/gif.latex?GS_%7Bg%2Cs%7D%20%3D%20%5Cfrac%7B%28E_%7Bg%2Cs%7D%20-%20%5Cbar%7Be%7D_g%29%20%7D%7Bs_g%7D" title="GS_{g,s} = \frac{(E_{g,s} - \bar{e}_g) }{s_g}" /> ,

where 
<img src="https://latex.codecogs.com/gif.latex?g%20%5Cin%20G" title="g\inG">, <img src="https://latex.codecogs.com/gif.latex?s%20%5Cin%20S" title="s\inS">, 

<img src="https://latex.codecogs.com/gif.latex?%5Cbar%7Be%7D_g" title="\bar{e}_g"> is the mean of all values for gene <img src="https://latex.codecogs.com/gif.latex?g" title="g"> in <img src="https://latex.codecogs.com/gif.latex?E" title="E"> and <img src="https://latex.codecogs.com/gif.latex?s_g" title="s_g"> is the standard deviation of all values for gene <img src="https://latex.codecogs.com/gif.latex?g" title="g"> in <img src="https://latex.codecogs.com/gif.latex?E" title="E">

Note that this is simply standardization of the experiment values of each gene (subtracting the mean and dividing by the standard deviation to obtain a mean of 0 and the standard deviation of 1) so that we achieve comparable scores when we later agglomerate these values for each term.

Defining <img src="https://latex.codecogs.com/gif.latex?T" title="T"> to be a set of terms (where each 
<img src="https://latex.codecogs.com/gif.latex?t%20%5Cin%20T" title="t\inT"> is a set of genes, i.e. <img src="https://latex.codecogs.com/gif.latex?t%20%3D%20%5C%7Bg_x%2C%20g_y%2C%20...%2C%20g_z%5C%7D" title="t = \{g_x, g_y, ..., g_z\}">), we finally define the agglomerated term scores matrix <img src="https://latex.codecogs.com/gif.latex?TS" title="TS"> (where rows correspond to genes and columns corresponds to samples s.t. the matrix has size <img src="https://latex.codecogs.com/gif.latex?%7CT%7C%20%5Ctimes%20n" title=" |T| \times n">) as:

<img src="https://latex.codecogs.com/gif.latex?TS_%7Bts%7D%20%3D%20%5Cfrac%7B1%7D%7B%7Ct%7C%7D%5Csum_%7Bg%20%5Cin%20t%7D%20GS_%7Bgs%7D" title="TS_{ts} = \frac{1}{|t|}\sum_{g \in t} GS_{gs}">,

where 
<img src="https://latex.codecogs.com/gif.latex?t%20%5Cin%20T" title="t\inT"> and <img src="https://latex.codecogs.com/gif.latex?s%20%5Cin%20S" title="s\inS">.

This is simply the average standardized "gene score" per each term per sample.

![Agglomerated Scores for all Enriched Terms per Sample](https://github.com/egeulgen/pathfindR/blob/master/vignettes/score_hmap.png?raw=true "Scoring per Sample")

# Usage

Basic usage:
```r
score_matrix <- calculate_scores(enrichment_table, expression_mat)
```

If a vector of cases are provided, the heat map is faceted by cases and controls:
```r
## Vector of "Case" IDs
case_vec <- c("Case1", "Case2", "Case3", "Case4", 
           "Case5", "Case6", "Case7", "Case8")

## Calculate agglomerated term scores and plot heat map split by cases and controls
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
