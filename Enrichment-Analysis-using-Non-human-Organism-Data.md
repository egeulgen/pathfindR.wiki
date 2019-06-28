If the user has omics results for an organism other than Homo sapiens, it is still possible to run `pathfindR` for enrichment analysis. This page contains a step-by-step guide on performing `pathfindR` analysis on non-human data.

For performing non-human active-subnetwork-oriented pathway enrichment analysis, the user needs the following resources:
* organism-specific protein interaction network (PIN) data
* organism-specific gene sets data

After obtaining and processing these data, the user can run `pathfindR` using custom parameters, as described below.

# Important Notes
* To have compatible gene symbols among the PIN, gene-sets and input genes, the user is advised to transform the provided symbols in the same way (e.g. convert every symbol to all capital letters: Dlgap5 >>> DLGAP5)
* Because the non-human organism-specific PIN will likely contain less interactions than the Homo sapiens PIN, pathfindR may result in less (or even no) enriched pathways.

# Organism-specific PIN data
We recommend obtaining the organism-specific PIN from [BioGRID](https://downloads.thebiogrid.org/BioGRID). Under "Current-Release", download `BIOGRID-ORGANISM-X.X.X.tab2.zip`. This contains PIN data for a large number of organisms. The data the user needs is named as `BIOGRID-ORGANISM-YOUR_ORGANISM-X.X.X.tab.txt` (e.g. BIOGRID-ORGANISM-Mus_musculus-3.5.169.tab.txt).

Regardless of the resource, the raw PIN should be processed to a SIF file. The first lines of an example SIF file is provided below:

```
MAP2K4	pp	FLNC
MYPN	pp	ACTN2
ACVR1	pp	FNTA
GATA2	pp	PML
RPA2	pp	STAT3
ARF1	pp	GGA3
```

Notice there are no headers and each line contains an interaction in the form `GeneA pp GeneB`, separated by tab.

# Organism-specific Gene Sets
We recommend using KEGG gene sets. Example code that uses the R package `KEGGREST` to obtain the mouse-specific pathways and the genes involved in each pathway is provided below. If using another organism, all the user has to do is to replace "mmu" with the organism code in the appropriate arguments.

``` R
# Create M.musculus KEGG Gene Sets ----------------------------------------

# Obtain list of M.musculus pathways
pathways_list <- KEGGREST::keggList("pathway", "mmu")

# Turn the identifiers of KEGGREST into KEGG-style pathway identifiers
pathway_codes <- sub("path:", "", names(pathways_list))

# Obtain and parse genes per each pathway
genes_by_pathway <- sapply(pathway_codes, function(pwid){
  pw <- KEGGREST::keggGet(pwid)
  pw <- pw[[1]]$GENE[c(FALSE, TRUE)] ## get gene symbols, not descriptions
  pw <- sub(";.+", "", pw) ## discard any remaining description
  pw <- pw[grepl("^[a-zA-Z0-9_-]*$", pw)] ## remove mistaken lines that cannot be gene symbols
  pw
})

## Form the custom genes object
mmu_kegg_genes <- genes_by_pathway
mmu_kegg_genes <- mmu_kegg_genes[sapply(mmu_kegg_genes, length) != 0]
mmu_kegg_genes <- sapply(mmu_kegg_genes, toupper)
saveRDS(mmu_kegg_genes, "mmu_kegg_genes.RDS")

## Form the custom pathways object
mmu_kegg_pathways <- KEGGREST::keggList("pathway", "mmu")
names(mmu_kegg_pathways) <- sub("path:", "", names(mmu_kegg_pathways))
mmu_kegg_pathways <- sub(" - Mus musculus \\(mouse\\)", "", mmu_kegg_pathways)
mmu_kegg_pathways <- mmu_kegg_pathways[names(mmu_kegg_pathways) %in% names(mmu_kegg_genes)]
saveRDS(mmu_kegg_pathways, "mmu_kegg_pathways.RDS")
```

# Running pathfindR Analysis on the Non-human Data
After obtaining the necessary PIN and gene sets data, the user can then perform `pathfindR` analysis by:
* Setting the `human_genes` arguments to `FALSE`
* Providing the full path to the sif file for the `pin_name_path` argument (it is crucial that the path/to/sif is the full path, this can be ensured by using the base R function `normalizePath`)
* Setting the `gene_sets` argument to "Custom"
* Providing the custom genes object to the argument `custom_genes`
* Providing the custom pathways object to the argument `custom_pathways`

An example is provided below:

``` R
# Enrichment Analysis with pathfindR --------------------------------------
library(pathfindR)

input_df <- readRDS("enrichment_input.RDS")
sif_path <- "full/path/to/mmusculusPIN.sif"
mmu_kegg_genes <- readRDS("mmu_kegg_genes.RDS")
mmu_kegg_pathways <- readRDS("mmu_kegg_pathways.RDS")

output_df <- run_pathfindR(input_df, human_genes = FALSE, pin_name_path = sif_path,
                           gene_sets = "Custom", 
                           custom_genes = mmu_kegg_genes, custom_pathways = mmu_kegg_pathways,
                           output_dir = "mus_musculus_enrichment")
```
