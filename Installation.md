# Important Notes
## Bioconductor Packages
pathfindR imports/depends on the following Bioconductor packages: `pathview`, `AnnotationDbi` and `org.Hs.eg.db`. You may need to install these via:
```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("pathview", version = "3.8")
BiocManager::install("AnnotationDbi", version = "3.8")
BiocManager::install("org.Hs.eg.db", version = "3.8")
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