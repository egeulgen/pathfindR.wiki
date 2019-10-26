If the user has omics results for an organism other than Homo sapiens, it is still possible to run `pathfindR` for enrichment analysis. This page contains a step-by-step guide on performing `pathfindR` analysis on non-human data.

For performing non-human active-subnetwork-oriented enrichment analysis, the user needs the following resources:
* organism-specific protein interaction network (PIN) data
* organism-specific gene sets data

After obtaining and processing these data, the user can run `pathfindR` using custom parameters, as described below.

> Important Note: Because the non-human organism-specific PIN will likely contain less interactions than the Homo sapiens PIN, pathfindR may result in less (or even no) enriched terms!

***

# Preparation of Necessary Data

## Organism-specific PIN data

We recommend obtaining the organism-specific protein-protein interaction network (PIN) from [STRING](https://stringdb-static.org/cgi/download.pl). You may choose the organism of your choice and find the PIN on the downloads page with the description "protein network data (scored links between proteins)". When processing, we recommend filtering the interactions using a link score threshold (e.g. 400).

Alternatively, you obtain the organism-specific PIN from [BioGRID](https://downloads.thebiogrid.org/BioGRID). Under "Current-Release", download `BIOGRID-ORGANISM-X.X.X.tab2.zip`. This contains PIN data for a large number of organisms. The data the user needs is named as `BIOGRID-ORGANISM-YOUR_ORGANISM-X.X.X.tab.txt` (e.g. BIOGRID-ORGANISM-Mus_musculus-3.5.169.tab.txt).

Regardless of the resource, the raw PIN data should be processed to a SIF file, each interactor should be specified with their gene symbols. The first 6 interactions from an example SIF file is provided below:

|         |   |        |
|:--------|:--|:-------|
|C2cd2    |pp |Ints2   |
|Apob     |pp |Gpt     |
|B4galnt1 |pp |Mettl1  |
|Ak5      |pp |Pde3b   |
|Espn     |pp |St8sia2 |
|Klhl31   |pp |Mss51   |

Notice there are no headers and each line contains an interaction in the form `GeneA pp GeneB`, separated by tab.

## Organism-specific Gene Sets
We recommend using KEGG gene sets. Example code that uses the R package `KEGGREST` to obtain the mouse-specific pathways and the genes involved in each pathway is provided below. If using another organism, all the user has to do is to replace "mmu" with the organism code in the appropriate arguments.

``` R
library(KEGGREST)
# Obtain list of M.musculus pathways
mmu_kegg_descriptions <- keggList("pathway", "mmu")

# Turn the identifiers of KEGGREST into KEGG-style pathway identifiers
kegg_ids <- sub("path:", "", names(mmu_kegg_descriptions))

# Obtain and parse genes per each pathway
mmu_kegg_genes <- sapply(kegg_ids, function(pwid){
  pw <- keggGet(pwid)
  pw <- pw[[1]]$GENE[c(FALSE, TRUE)] ## get gene symbols, not descriptions
  pw <- sub(";.+", "", pw) ## discard any remaining description
  pw <- pw[grep("^[A-Za-z0-9_-]+(\\@)?$", pw)] ## remove mistaken lines that cannot be gene symbols
  pw <- unique(toupper(pw)) ## turn to upper case and keep unique symbols
  pw
})

## Filter list to exclude terms with 0 genes (metabolic pathways)
mmu_kegg_genes <- mmu_kegg_genes[sapply(mmu_kegg_genes, length) != 0]

## Form the custom descriptions vector
names(mmu_kegg_descriptions) <- sub("path:", "", names(mmu_kegg_descriptions))
mmu_kegg_descriptions <- sub(" - Mus musculus \\(mouse\\)", "", mmu_kegg_descriptions)
mmu_kegg_descriptions <- mmu_kegg_descriptions[names(mmu_kegg_descriptions) %in% names(mmu_kegg_genes)]

## Save both as RDS files for later use
saveRDS(mmu_kegg_genes, "mmu_kegg_genes.RDS")
saveRDS(mmu_kegg_descriptions, "mmu_kegg_descriptions.RDS")
```

***

# Running pathfindR Analysis on the Non-Human Data

After obtaining the necessary PIN and gene sets data, the user can then perform `pathfindR` analysis by:
* Setting the `convert2alias` arguments to `FALSE` (because the alias conversion only works on H.sapiens genes)
* Providing the full path to the sif file to the `pin_name_path` argument
* Setting the `gene_sets` argument to "Custom"
* Providing the custom gene sets list to the argument `custom_genes`
* Providing the custom descriptions vector to the argument `custom_descriptions`

An example is provided below:

``` R
library(pathfindR)

mmu_kegg_genes <- readRDS("mmu_kegg_genes.RDS")
mmu_kegg_descriptions <- readRDS("mmu_kegg_descriptions.RDS")

output_df <- run_pathfindR(input = input_df,
                           convert2alias = FALSE,
                           gene_sets = "Custom",
                           custom_genes = mmu_kegg_genes,
                           custom_descriptions = mmu_kegg_descriptions,
                           pin_name_path = "/path/to/mmu.sif")
```
