# Welcome to the pathfindR Wiki

pathfindR is a tool for active-subnetwork-oriented gene set enrichment analysis. The main aim of the package is to identify active subnetworks in a protein-protein interaction network (PIN) using a user-provided list of genes and associated p values then performing enrichment analyses on the identified subnetworks, discovering enriched terms (i.e. pathways, ontologies, TF target gene sets etc.) that possibly underlie the phenotype of interest.

pathfindR also offers functionalities to cluster the enriched terms and identify representative terms in each cluster, to score the enriched terms per sample and to visualize analysis results.

The enrichment, clustering and other methods implemented in pathfindR are described in detail in Ulgen E, Ozisik O, Sezerman OU. 2019. pathfindR: An R Package for Comprehensive Identification of Enriched Pathways in Omics Data Through Active Subnetworks. Front. Genet. [doi:10.3389/fgene.2019.00858](https://www.frontiersin.org/articles/10.3389/fgene.2019.00858/full).

## Pages
* [Installation](https://github.com/egeulgen/pathfindR/wiki/Installation)
    * [Installation via `pak`](https://github.com/egeulgen/pathfindR/wiki/Installation#installation-via-pak)
    * [Important Notes](https://github.com/egeulgen/pathfindR/wiki/Installation#important-notes)
    * [Installation of pathfindR](https://github.com/egeulgen/pathfindR/wiki/Installation#installation-of-pathfindr)
* [Frequently encountered issues](https://github.com/egeulgen/pathfindR/wiki/Frequently-encountered-issues)
    * [Did not find any enriched terms!](https://github.com/egeulgen/pathfindR/wiki/Frequently-encountered-issues#did-not-find-any-enriched-terms)
    * [Error in { : task 1 failed - "cannot open the connection"](https://github.com/egeulgen/pathfindR/wiki/Frequently-encountered-issues#error-in---task-1-failed---cannot-open-the-connection)
* [Retrieving PIN and Gene Sets Data](https://github.com/egeulgen/pathfindR/wiki/Retrieving-PIN-and-Gene-Sets-Data)
    * [Get PIN File](https://github.com/egeulgen/pathfindR/wiki/Retrieving-PIN-and-Gene-Sets-Data#get-pin-file)
    * [Get Gene Sets List](https://github.com/egeulgen/pathfindR/wiki/Retrieving-PIN-and-Gene-Sets-Data#get-gene-sets-list)
* [Active-subnetwork-oriented Enrichment Documentation](https://github.com/egeulgen/pathfindR/wiki/Active-subnetwork-oriented-Enrichment-Documentation)
    * [Overview](https://github.com/egeulgen/pathfindR/wiki/Active-subnetwork-oriented-Enrichment-Documentation#overview-of-active-subnetwork-oriented-enrichment-analysis)
    * [All Arguments of `run_pathfindR()`](https://github.com/egeulgen/pathfindR/wiki/Active-subnetwork-oriented-Enrichment-Documentation#all-arguments-of-run_pathfindr)
    * [Specifying the Output Directory](https://github.com/egeulgen/pathfindR/wiki/Active-subnetwork-oriented-Enrichment-Documentation#specifying-the-output-directory)
    * [Changing the Gene Sets Used for Enrichment Analyses](https://github.com/egeulgen/pathfindR/wiki/Active-subnetwork-oriented-Enrichment-Documentation#changing-the-gene-sets-used-for-enrichment-analyses)
    * [Filtering Enriched Terms by Adjusted-p Values](https://github.com/egeulgen/pathfindR/wiki/Active-subnetwork-oriented-Enrichment-Documentation#filtering-enriched-terms-by-adjusted-p-values)
    * [Changing the Protein-protein Interaction Network](https://github.com/egeulgen/pathfindR/wiki/Active-subnetwork-oriented-Enrichment-Documentation#changing-the-protein-protein-interaction-network)
    * [Selecting the Active Subnetwork Search Algorithm](https://github.com/egeulgen/pathfindR/wiki/Active-subnetwork-oriented-Enrichment-Documentation#selecting-the-active-subnetwork-search-algorithm)
* [Clustering Documentation](https://github.com/egeulgen/pathfindR/wiki/Clustering-Documentation)
    * [Hierarchical Clustering](https://github.com/egeulgen/pathfindR/wiki/Clustering-Documentation#hierarchical-clustering)
    * [Heuristic Fuzzy Multiple-linkage Partitioning](https://github.com/egeulgen/pathfindR/wiki/Clustering-Documentation#heuristic-fuzzy-multiple-linkage-partitioning)
* [Comparison of 2 pathfindR Results](https://github.com/egeulgen/pathfindR/wiki/Comparison-of-2-pathfindR-Results)
* [Enriched Term Scoring](https://github.com/egeulgen/pathfindR/wiki/Enriched-Term-Scoring)
* [Visualization of Enrichment Results](https://github.com/egeulgen/pathfindR/wiki/Visualization-of-Enrichment-Results)
    * [Bubble Chart of Enrichment Results
](https://github.com/egeulgen/pathfindR/wiki/Visualization-of-Enrichment-Results#bubble-chart-of-enrichment-results)
    * [Term-Gene Heatmap](https://github.com/egeulgen/pathfindR/wiki/Visualization-of-Enrichment-Results#term-gene-heatmap)
    * [Term-Gene Graph](https://github.com/egeulgen/pathfindR/wiki/Visualization-of-Enrichment-Results#term-gene-graph)
    * [UpSet Plot of Enriched Terms](https://github.com/egeulgen/pathfindR/wiki/Visualization-of-Enrichment-Results#upset-plot-of-enriched-terms)
* [Visualization of Enriched Terms](https://github.com/egeulgen/pathfindR/wiki/Visualization-of-Enriched-Terms)
* [Analysis Using Custom Gene Sets](https://github.com/egeulgen/pathfindR/wiki/Analysis-Using-Custom-Gene-Sets)
* [Analysis using Non-Human Organism Data](https://github.com/egeulgen/pathfindR/wiki/Analysis-using-Non-Human-Organism-Data)
* [How to run pathfindR using Docker image](https://github.com/egeulgen/pathfindR/wiki/How-to-run-pathfindR-using-Docker-image)