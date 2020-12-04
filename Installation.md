# Installation via `pak`

[pak](https://pak.r-lib.org/) installs R packages from CRAN, Bioconductor, GitHub, and local files and directories. It is fast, reliable, and secure. Installation via `pak` is preferable given pathfindR's Bioconductor dependencies.

```r
install.packages("pak") # if you have not installed "pak"
pak::pkg_install("pathfindR")
```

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
install.packages("pak") # if you have not installed "pak"
pak::pkg_install("egeulgen/pathfindR")
```

## From the command line (development):
```bash
git clone https://github.com/egeulgen/pathfindR.git
R CMD INSTALL pathfindR
```

## Docker images

```bash
# pull the image for the latest release
docker pull egeulgen/pathfindr:latest

# pull the image for a specific version (e.g., 1.4.1)
docker pull egeulgen/pathfindr:1.4.1

# pull the image for the development version
docker pull egeulgen/pathfindr:dev
```
