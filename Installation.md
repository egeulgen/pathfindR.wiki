# Important note
pathfindR imports/depends on the following Bioconductor packages: 'pathview' 'AnnotationDbi' 'org.Hs.eg.db'. You may need to install these via:
```r
## try http:// if https:// URLs are not supported
source("https://bioconductor.org/biocLite.R")
biocLite("pathview", "AnnotationDbi", "org.Hs.eg.db")
```
# Installation of pathfindR
From CRAN (release):
```r
install.packages("pathfindR")
```

From GitHub (development):
```r
install.packages("devtools") # if you have not installed "devtools" package
devtools::install_github("egeulgen/pathfindR")
```

From the command line (development):
```bash
git clone https://github.com/egeulgen/pathfindR.git
R CMD INSTALL git2r
```