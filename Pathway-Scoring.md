![Pathway Scoring per Sample](https://github.com/egeulgen/pathfindR/blob/master/vignettes/pw_score_hmap.png?raw=true "Pathway Scoring per Sample")
 
The function `calculate_pw_scores` can be used to calculate the pathway scores per sample. This allows the user to individually examine the scores and infer whether a pathway is activated or repressed in a given sample.

For a set of pathways <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;P&space;=&space;\{P_1,&space;P_2,&space;...&space;,&space;P_k\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;P&space;=&space;\{P_1,&space;P_2,&space;...&space;,&space;P_k\}" title="P = \{P_1, P_2, ... , P_k\}" /></a>, where each <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;P_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;P_i" title="P_i" /></a> contains a set of genes, i.e. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;P_i&space;=&space;\{g_1,&space;g_2,&space;...\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;P_i&space;=&space;\{g_1,&space;g_2,&space;...\}" title="P_i = \{g_1, g_2, ...\}" /></a>, the pathway score matrix _PS_ is defined as:

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;PS_{p,s}&space;=&space;\frac{1}{k}&space;\sum_{g&space;\in&space;P_p}&space;GS_{g,s}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;PS_{p,s}&space;=&space;\frac{1}{k}&space;\sum_{g&space;\in&space;P_p}&space;GS_{g,s}" title="PS_{p,s} = \frac{1}{k} \sum_{g \in P_p} GS_{g,s}" /></a> for each pathway _p_ and for each sample _s_.

_GS_ is the gene score per sample matrix and is defined as:
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;GS_{g,s}&space;=&space;(EM_{g,s}&space;-&space;\bar{x}_g)&space;/&space;sd_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;GS_{g,s}&space;=&space;(EM_{g,s}&space;-&space;\bar{x}_g)&space;/&space;sd_g" title="GS_{g,s} = (EM_{g,s} - \bar{x}_g) / sd_g" /></a> where _EM_ is the expression matrix (columns are samples, rows are genes), <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\bar{x}_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\bar{x}_g" title="\bar{x}_g" /></a> is the mean expression value of the gene and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;sd_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;sd_g" title="sd_g" /></a> is the standard deviaton of the expression values for the gene.

An example application is provided below:

```r
## Pathway data frame
pws_table <- pathfindR::RA_clustered
# selecting "Representative" pathways for clear visualization
pws_table <- pws_table[pws_table$Status == "Representative", ]

## Expression matrix
exp_mat <- pathfindR::RA_exp_mat

## Vector of "Case" IDs
cases <- c("GSM389703", "GSM389704", "GSM389706", "GSM389708", 
           "GSM389711", "GSM389714", "GSM389716", "GSM389717", 
           "GSM389719", "GSM389721", "GSM389722", "GSM389724", 
           "GSM389726", "GSM389727", "GSM389730", "GSM389731", 
           "GSM389733", "GSM389735")

## Calculate pathway scores and plot heatmap
score_matrix <- calculate_pw_scores(pws_table, exp_mat, cases)
```