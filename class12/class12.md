# Class 12: RNA seq with DESeq2
Vesta Baumgartner (TSN 200477701)

## Background

## Data Import

``` r
# read in the csv files
counts <- read.csv("airway_scaledcounts.csv", row.names=1)
metadata <-  read.csv("airway_metadata.csv")
```

``` r
head(counts)
```

                    SRR1039508 SRR1039509 SRR1039512 SRR1039513 SRR1039516
    ENSG00000000003        723        486        904        445       1170
    ENSG00000000005          0          0          0          0          0
    ENSG00000000419        467        523        616        371        582
    ENSG00000000457        347        258        364        237        318
    ENSG00000000460         96         81         73         66        118
    ENSG00000000938          0          0          1          0          2
                    SRR1039517 SRR1039520 SRR1039521
    ENSG00000000003       1097        806        604
    ENSG00000000005          0          0          0
    ENSG00000000419        781        417        509
    ENSG00000000457        447        330        324
    ENSG00000000460         94        102         74
    ENSG00000000938          0          0          0

``` r
head(metadata)
```

              id     dex celltype     geo_id
    1 SRR1039508 control   N61311 GSM1275862
    2 SRR1039509 treated   N61311 GSM1275863
    3 SRR1039512 control  N052611 GSM1275866
    4 SRR1039513 treated  N052611 GSM1275867
    5 SRR1039516 control  N080611 GSM1275870
    6 SRR1039517 treated  N080611 GSM1275871

``` r
dim(counts)
```

    [1] 38694     8

> Q1. How many genes are in this dataset?

``` r
nrow(counts)
```

    [1] 38694

38694

> Q2. How many total samples (experiments) and of those how many
> “control” samples are there?

``` r
metadata
```

              id     dex celltype     geo_id
    1 SRR1039508 control   N61311 GSM1275862
    2 SRR1039509 treated   N61311 GSM1275863
    3 SRR1039512 control  N052611 GSM1275866
    4 SRR1039513 treated  N052611 GSM1275867
    5 SRR1039516 control  N080611 GSM1275870
    6 SRR1039517 treated  N080611 GSM1275871
    7 SRR1039520 control  N061011 GSM1275874
    8 SRR1039521 treated  N061011 GSM1275875

``` r
nrow(metadata)
```

    [1] 8

to see number of controls

``` r
table(metadata$dex)
```

    control treated 
          4       4 

another way to see the number of controls:

``` r
sum( metadata$dex == "control" )
```

    [1] 4

8 experiments and 4 controls

## Analysis

Let’s extract out just the “control” samples and then separate
data.frame with the “treated” samples.

library(dplyr) control \<- metadata %\>% filter(dex==“control”)
control.counts \<- counts %\>% select(control\$id) control.mean \<-
rowSums(control.counts)/4 head(control.mean) \> Q3. How would you make
the above code more robust?

This way is more robust when it comes to adding more samples:

``` r
control.inds <- metadata$dex == "control"
control.counts <- counts[ , control.inds]
head(control.counts)
```

                    SRR1039508 SRR1039512 SRR1039516 SRR1039520
    ENSG00000000003        723        904       1170        806
    ENSG00000000005          0          0          0          0
    ENSG00000000419        467        616        582        417
    ENSG00000000457        347        364        318        330
    ENSG00000000460         96         73        118        102
    ENSG00000000938          0          1          2          0

> Q4.Let’s extract out just the “treated” samples now too.

``` r
treated.inds <- metadata$dex == "treated"
treated.counts <- counts[ , treated.inds]
head(treated.counts)
```

                    SRR1039509 SRR1039513 SRR1039517 SRR1039521
    ENSG00000000003        486        445       1097        604
    ENSG00000000005          0          0          0          0
    ENSG00000000419        523        371        781        509
    ENSG00000000457        258        237        447        324
    ENSG00000000460         81         66         94         74
    ENSG00000000938          0          0          0          0

``` r
control.means <- rowMeans(control.counts)
treated.means <- rowMeans(treated.counts)

meancounts <- data.frame(control.means, treated.means)
head(meancounts)
```

                    control.means treated.means
    ENSG00000000003        900.75        658.00
    ENSG00000000005          0.00          0.00
    ENSG00000000419        520.50        546.00
    ENSG00000000457        339.75        316.50
    ENSG00000000460         97.25         78.75
    ENSG00000000938          0.75          0.00

> Q5. create a scatter plot showing the mean of the treated samples
> against the mean of the control samples.

``` r
plot(meancounts[, 1], meancounts[, 2], xlab = "Control", ylab = "Treated")
```

![](class12_files/figure-commonmark/unnamed-chunk-13-1.png)

> Q6. Try plotting both axes on a log scale in both base R and ggplot

``` r
plot(meancounts, log="xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](class12_files/figure-commonmark/unnamed-chunk-14-1.png)

``` r
library(ggplot2)

ggplot(meancounts) + 
    aes(control.means, treated.means) +
    geom_point(alpha=0.2) +
    scale_x_log10() +
    scale_y_log10()
```

    Warning in scale_x_log10(): log-10 transformation introduced infinite values.

    Warning in scale_y_log10(): log-10 transformation introduced infinite values.

![](class12_files/figure-commonmark/unnamed-chunk-15-1.png)

We often use the metric of “fold-change.” This is the log fraction of
treated over control

``` r
log2(40/20)
```

    [1] 1

``` r
log2(10/20)
```

    [1] -1

``` r
log2(80/20)
```

    [1] 2

``` r
meancounts$log2fc <- log2(meancounts$treated.means/
                          meancounts$control.means)
head(meancounts)
```

                    control.means treated.means      log2fc
    ENSG00000000003        900.75        658.00 -0.45303916
    ENSG00000000005          0.00          0.00         NaN
    ENSG00000000419        520.50        546.00  0.06900279
    ENSG00000000457        339.75        316.50 -0.10226805
    ENSG00000000460         97.25         78.75 -0.30441833
    ENSG00000000938          0.75          0.00        -Inf

The odd NaN and -Inf values in here are all due to the zero count genes
that we need to remove before doing any real analysis - as we can’t say
anything about them anyway (we have no data for them!).

``` r
to.keep <- rowSums( meancounts[, 1:2] ) > 10
mycounts <- meancounts[to.keep, ]
```

> Q. How many genes do we have left after this filter?

we have 16490 genes left after this filter.

``` r
dim(mycounts)
```

    [1] 16490     3

> Q8. How many genes are “up-regulated” with a log2fc \>= +2?

``` r
up.ind <- mycounts$log2fc >= 2
sum(up.ind)
```

    [1] 127

## DESeq analysis

Ok let’s do this properly and put some stats behind these numbers…

``` r
library(DESeq2)
```

For DESeq we need to supply 3 things in a very specific data structure:

- countData (our counts)
- colData (our metadata)
- design (the setup of our experiments)

``` r
dds <- DESeqDataSetFromMatrix(countData = counts,
                              colData = metadata,
                              design = ~dex)
```

    converting counts to integer mode

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

``` r
dds <- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

``` r
res <- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163017
    ENSG00000000005        NA
    ENSG00000000419  0.175937
    ENSG00000000457  0.961682
    ENSG00000000460  0.815805
    ENSG00000000938        NA

If you do many, many tests, it increases the odds that one of your tests
will be significant just due to random chance. An adjusted p-value
accounts for the number of tests.

For example, if we did 20,000 variations of a test, with a alpha
threshold p-value of 0.05, which is typically considered significant,
1000 of those tests would seem significant even if they weren’t.

``` r
20000 * 0.05
```

    [1] 1000

## Save our results

First, we’ll save our results by using write csv

``` r
write.csv(res, file="my_results.csv")
```

## Summary results figure

A common summary figure combines log2 fold changes with adjusted
P-values and is called a Volcano plot:

The red lines will separate things that are highly upregulated or
downregulated (to the left of the first line and to the right of the
second line are high upregulated or low downregulated).

``` r
ggplot(res) +
    aes(log2FoldChange, -log(padj)) + 
    geom_point() +
    geom_vline(xintercept = c(+2, -2), col="red") +
    geom_hline(yintercept = -log(0.5), col="red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](class12_files/figure-commonmark/unnamed-chunk-29-1.png)

Let’s add some color

``` r
my_cols <- rep("gray", nrow(res))
my_cols[ res$log2FoldChange >=2] <- "pink"
my_cols[ res$log2FoldChange <=-2] <- "lightblue"
my_cols[ res$padj > 0.05 ] <- "gray"

ggplot(res) +
    aes(log2FoldChange, -log(padj)) + 
    geom_point() +
    geom_vline(xintercept = c(+2, -2), col="red") +
    geom_hline(yintercept = -log(0.5), col="red") + 
    geom_point(color = my_cols)
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).
    Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](class12_files/figure-commonmark/unnamed-chunk-30-1.png)

## Adding annotation data

``` r
library("AnnotationDbi")
library("org.Hs.eg.db")
```

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

``` r
res$symbol <- mapIds(org.Hs.eg.db,
                     keys=row.names(res), # Our genenames
                     keytype="ENSEMBL",        # The format of our genenames
                     column="SYMBOL")          # The new format we want to add
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$genename <- mapIds(org.Hs.eg.db,
                     keys=row.names(res), # Our genenames
                     keytype="ENSEMBL",        # The format of our genenames
                     column="GENENAME")          # The new format we want to add
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$entrez <- mapIds(org.Hs.eg.db,
                     keys=row.names(res), # Our genenames
                     keytype="ENSEMBL",        # The format of our genenames
                     column="ENTREZID")          # The new format we want to add
```

    'select()' returned 1:many mapping between keys and columns

``` r
write.csv(res, file="my_results_annotated.csv")
```
