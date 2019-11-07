# Important Notes
## Bioconductor Packages
pathfindR depends on the following Bioconductor packages to function properly: `KEGGREST`, `KEGGgraph`, `AnnotationDbi` and `org.Hs.eg.db`. You may need to install these via:
```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("KEGGREST")
BiocManager::install("KEGGgraph")
BiocManager::install("AnnotationDbi")
BiocManager::install("org.Hs.eg.db")
```
## Configuration of Java on Windows
After Java is installed, the environment variables `PATH` and `JAVA_HOME` should be configured for pathfindR to work properly. For instructions, see [here](https://www.java.com/en/download/help/path.xml) or [here](https://stackoverflow.com/questions/15796855/java-is-not-recognized-as-an-internal-or-external-command).

# Installation of pathfindR
## From CRAN (release):
```r
install.packages("pathfindR")
```

## From GitHub (development):
```r
install.packages("devtools") # if you have not installed "devtools" package
devtools::install_github("egeulgen/pathfindR")
```

## From the command line (development):
```bash
git clone https://github.com/egeulgen/pathfindR.git
R CMD INSTALL pathfindR
```

## Docker images
```bash
# pull image for latest release
docker pull egeulgen/pathfindr:latest

# pull image for specific version (e.g. 1.3.0)
docker pull egeulgen/pathfindr:1.3.0

# pull image for development version
docker pull egeulgen/pathfindr:dev
```