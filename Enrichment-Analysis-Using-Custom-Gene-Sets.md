# pathfindR Analysis with Custom Gene Sets

It is possible to use `run_pathfindR()` with custom gene sets. Here we provide an example application with a gene set consisting of targets of two transcription factors.

We first load and prepare the gene sets:

    ## CREB target genes
    CREB_targets <- normalizePath(system.file("extdata/CREB.txt",
                                          package = "pathfindR"))
    CREB_targets <- read.delim(CREB_targets, skip = 2, header = FALSE, stringsAsFactors = FALSE)
    CREB_targets <- CREB_targets$V1
    
    ## MYC target genes
    MYC_targets <- normalizePath(system.file("extdata/MYC.txt",
                                          package = "pathfindR"))
    MYC_targets <- read.delim(MYC_targets, skip = 2, header = FALSE, stringsAsFactors = FALSE)
    MYC_targets <- MYC_targets$V1
    
    ## Prep for use
    custom_genes <- list(CREB_targets, MYC_targets)
    names(custom_genes) <- c("TF1", "TF2")
    
    custom_pathways <- c("CREB target genes", "MYC target genes")
    names(custom_pathways) <- c("TF1", "TF2")

We next prepare an example input, because of the way we choose genes we expect significant enrichment for MYC targets (50 MYC target genes + 5 CREB target genes). Because this is only an example, we set the logFC values to 1.5 and the adj.P.Vals to 0.001:

    set.seed(123)
    selected_genes <- sample(MYC_targets, 50)
    selected_genes <- c(selected_genes,
                        sample(CREB_targets, 5))
    input <- data.frame(Gene.symbol = selected_genes,
                        logFC = 1.5,
                        adj.P.Val = 0.001)

Finally, we run the wrapper script `run_pathfindR` using the custom genes as the gene sets:

    custom_result <- run_pathfindR(input, 
                                   gene_sets = "Custom", 
                                   custom_genes = custom_genes, 
                                   custom_pathways = custom_pathways, 
                                   iterations = 1)

The most significantly enriched gene set is, unsurprisingly, "MYC target genes". Interestingly, through interaction information, pathfindR was also able to identify significant enrichment for "CREB target genes" as well.

       ID           Pathway Fold_Enrichment occurrence   lowest_p  highest_p
    1 TF2  MYC target genes          14.550          1 4.0284e-09 4.0284e-09
    2 TF1 CREB target genes          35.353          1 3.7408e-03 3.7408e-03
                                                                                                                                                                                                                                                                                                                                                Up_regulated
    1 AGMAT, ANGPT2, ANKRD13B, BATF3, C19orf26, C2CD2L, COMMD8, CTSF, CUL5, DOPEY1, ELAVL3, ENO3, FCHSD2, GATA5, HMGN2, HMHA1, HOXA1, IGF2R, IL1RAPL1, IPO4, KAT5, MAFF, MCM8, MEPCE, MPV17, NCOA6, NIT1, OSR1, PDP2, PICALM, PPP1R3B, PPP1R3C, PRMT1, PUS1, RNF43, SEC11C, SLC12A5, SMC3, TCF4, TEF, TFB2M, THUMPD2, TIAL1, UBR4, UBXN1, UTY, YPEL5, ZNF771
    2                                                                                                                                                                                                                                                                                                                         AREG, CCBL1, MAFF, OSR1, SPAG9
      Down_regulated
    1               
    2  

