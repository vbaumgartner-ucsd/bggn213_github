# Class 7: Machine Learning 1
Vesta Baumgartner (TSN 200477701)

## Background

Today we will explore some unsupervised machine learning methods that
are very popular in bioinformatics, including clustering and
dimensionality reduction methods.

## K-means clustering

The main function in “base R’ for K-means is called `kmeans()`.

Before going too deep, let’s make up some data to cluster where we know
what the answer should be. For this we can use the `rnorm()` function

``` r
rnorm(10)
```

     [1]  0.1724274  0.9011115 -1.4166898  0.5243188  0.2185055  0.5395263
     [7] -0.2962705  0.7048578  1.2020964  1.5934416

``` r
hist( rnorm(10000) )
```

![](class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -3:

``` r
x <- c( rnorm(30, mean=3),
        rnorm(30, mean=-3) )

x
```

     [1]  4.1144847  3.3521494  3.2726949  0.8700266  3.4964971  2.6186524
     [7]  2.7667026  3.8994856  2.2006186  4.0387900  3.4235015  3.0465171
    [13]  1.8541912  2.0240672  3.4424321  0.6269468  4.9620163  0.7002569
    [19]  0.3331463  3.8196739  2.6614358  1.7981321  4.3904624  1.2463151
    [25]  2.8452827  2.8633426  2.9930378  3.7193848  3.4726957  1.5589486
    [31] -2.8152941 -2.0395866 -3.2761017 -1.3436327 -3.4924581 -1.5682102
    [37] -3.0575792 -3.1705528 -3.9397594 -3.8528563 -3.7596569 -2.2668953
    [43] -1.3671853 -2.6976082 -2.0915712 -4.1623215 -1.7639236 -2.0321867
    [49] -1.1756521 -3.3961590 -1.3169350 -2.4860066 -3.2371001 -3.3589870
    [55] -3.0842261 -2.3858558 -1.2925359 -3.2243308 -3.2088793 -4.5873882

``` r
z <- cbind(x=x, y=rev( x))
z
```

                   x          y
     [1,]  4.1144847 -4.5873882
     [2,]  3.3521494 -3.2088793
     [3,]  3.2726949 -3.2243308
     [4,]  0.8700266 -1.2925359
     [5,]  3.4964971 -2.3858558
     [6,]  2.6186524 -3.0842261
     [7,]  2.7667026 -3.3589870
     [8,]  3.8994856 -3.2371001
     [9,]  2.2006186 -2.4860066
    [10,]  4.0387900 -1.3169350
    [11,]  3.4235015 -3.3961590
    [12,]  3.0465171 -1.1756521
    [13,]  1.8541912 -2.0321867
    [14,]  2.0240672 -1.7639236
    [15,]  3.4424321 -4.1623215
    [16,]  0.6269468 -2.0915712
    [17,]  4.9620163 -2.6976082
    [18,]  0.7002569 -1.3671853
    [19,]  0.3331463 -2.2668953
    [20,]  3.8196739 -3.7596569
    [21,]  2.6614358 -3.8528563
    [22,]  1.7981321 -3.9397594
    [23,]  4.3904624 -3.1705528
    [24,]  1.2463151 -3.0575792
    [25,]  2.8452827 -1.5682102
    [26,]  2.8633426 -3.4924581
    [27,]  2.9930378 -1.3436327
    [28,]  3.7193848 -3.2761017
    [29,]  3.4726957 -2.0395866
    [30,]  1.5589486 -2.8152941
    [31,] -2.8152941  1.5589486
    [32,] -2.0395866  3.4726957
    [33,] -3.2761017  3.7193848
    [34,] -1.3436327  2.9930378
    [35,] -3.4924581  2.8633426
    [36,] -1.5682102  2.8452827
    [37,] -3.0575792  1.2463151
    [38,] -3.1705528  4.3904624
    [39,] -3.9397594  1.7981321
    [40,] -3.8528563  2.6614358
    [41,] -3.7596569  3.8196739
    [42,] -2.2668953  0.3331463
    [43,] -1.3671853  0.7002569
    [44,] -2.6976082  4.9620163
    [45,] -2.0915712  0.6269468
    [46,] -4.1623215  3.4424321
    [47,] -1.7639236  2.0240672
    [48,] -2.0321867  1.8541912
    [49,] -1.1756521  3.0465171
    [50,] -3.3961590  3.4235015
    [51,] -1.3169350  4.0387900
    [52,] -2.4860066  2.2006186
    [53,] -3.2371001  3.8994856
    [54,] -3.3589870  2.7667026
    [55,] -3.0842261  2.6186524
    [56,] -2.3858558  3.4964971
    [57,] -1.2925359  0.8700266
    [58,] -3.2243308  3.2726949
    [59,] -3.2088793  3.3521494
    [60,] -4.5873882  4.1144847

``` r
plot(z)
```

![](class07_files/figure-commonmark/unnamed-chunk-5-1.png)

kmeans() clusters the points around a group center which represents the
mean.

``` r
kmeans(z, 2)
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.747063 -2.715048
    2 -2.715048  2.747063

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 68.12515 68.12515
     (between_SS / total_SS =  86.8 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
k <- kmeans(z,2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.747063 -2.715048
    2 -2.715048  2.747063

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 68.12515 68.12515
     (between_SS / total_SS =  86.8 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustering result (i.e. the “clustering
> vector” or “cluster”)

``` r
k$cluster
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure showing our data colored by cluster
> membership and for bonus points add the cluster centers in a different
> color

First, we’ll see if we can just change the colors

``` r
plot(z, col= "magenta")
```

![](class07_files/figure-commonmark/unnamed-chunk-9-1.png)

We can also change the colors using color number codes. For example,
blue is 4

``` r
plot(z, col=4)
```

![](class07_files/figure-commonmark/unnamed-chunk-10-1.png)

If we assign the colors using this script, it just “recycles” the colors
meaning it alternates assigning th epoitns magenta or blue. We need a
way to assign the colors by cluster group so this isn’t quite right…

``` r
plot(z, col=c( "magenta", "blue") )
```

![](class07_files/figure-commonmark/unnamed-chunk-11-1.png)

Here is how we can assign the clusters separate colors:

``` r
plot(z, col = k$cluster)
```

![](class07_files/figure-commonmark/unnamed-chunk-12-1.png)

Now let’s add a center point to each cluster

``` r
plot(z, col=k$cluster)
points(k$centers, col = "blue", pch=10, cex = 1.5)
```

![](class07_files/figure-commonmark/unnamed-chunk-13-1.png)

> Q. Run kmeans and cluster into 4 groups and show the results figure as
> above.

``` r
k4 <- kmeans(z,4)
k4
```

    K-means clustering with 4 clusters of sizes 18, 10, 12, 20

    Cluster means:
              x         y
    1  3.450696 -3.232820
    2 -2.311294  1.321265
    3  1.691613 -1.938389
    4 -2.916925  3.459962

    Clustering vector:
     [1] 1 1 1 3 1 1 1 1 3 1 1 3 3 3 1 3 1 3 3 1 1 1 1 3 3 1 3 1 1 3 2 4 4 4 4 4 2 4
    [39] 2 4 4 2 2 4 2 4 2 2 4 4 4 2 4 4 4 4 2 4 4 4

    Within cluster sum of squares by cluster:
    [1] 19.364601  9.738796 14.417083 25.447590
     (between_SS / total_SS =  93.3 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
plot(z, col=k4$cluster)
points(k4$centers, col = "blue", pch=15, cex = 1.5)
```

![](class07_files/figure-commonmark/unnamed-chunk-15-1.png)

This shows that you need to think carefully about the number of cluster
groups you specify!!

> Q. Run kmeans with different values of `centers` between 1 and 10

``` r
ans <- NULL

for(i in 1:10) {
  cat (i, "\n")
  k_interative <- kmeans(z, centers = i)
  ans <- c(ans, k_interative$tot.withinss)
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
ans
```

     [1] 1031.28993  136.25029  101.90683   88.90405   55.96529   41.55780
     [7]   46.88999   33.36313   26.44549   27.81623

``` r
plot(ans, typ="o")
```

![](class07_files/figure-commonmark/unnamed-chunk-18-1.png)

## Hierarchical Clustering

The main function of Hierarchical Clustering in base R is called
`hclust()`.

This function does not take our “raw” data for clustering rather you
must provide it with a “distance matrix” computed from your data.
printing dist() shows the distance between each point. To read it,
follow for example, point one on the first column and 2 on the first
row. This tells you points 1 and 2 are 1.55 apart. Here I haven’t saved
the dist(z) printout but I’m just making a note of it in case this is
useful information to have for later.

``` r
d <- dist(z)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col= 'red')
```

![](class07_files/figure-commonmark/unnamed-chunk-19-1.png)

We can “cut” our tree at a given height to yield groupings
(i.e. clusters). In R we do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a give `h=` height
value.

``` r
grps <-cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data `z` colored by our Hierarchical
> Clustering results… FINISH THIS!!!

``` r
plot(z, col=grps)
```

![](class07_files/figure-commonmark/unnamed-chunk-22-1.png)

## PCA: principle component analysis

what is it? PCA projects the features onto the principal components. The
motivation is to educe the features dimensionality while only losing a
small amount of information.

the objectives of PCA are to: -reduce dimensionality -visualize
multidimensional data -to choose the most useful variables (features)
-to identify groupings of objects (e.g. genes/samples) -to identify
outliers

Here we play with some silly data on the unhealthy eating habits of
folks from the UK.

### Data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-24-1.png)

A plot that is somewhat useful is a pairs plot: To read it, you follow
the columns/rows and where the country rectangle intersects is the plot
that compares those two countries’ foods. For ex, the top and second
from right box is comparing England and Wales. If a dot is to the left
of the diagonal, England eats more of that food.

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-25-1.png)

``` r
library(pheatmap)

pheatmap(x)
```

![](class07_files/figure-commonmark/unnamed-chunk-26-1.png)

We saw that these graphs we tried to make to represent the different
diets are difficult to interpret because there are so many variables,
making it hard to find relationships. We need a different way to
respresent this data…

\#PCA to the rescue

The main function in “base R” for PCA is called `prcomp()`

For this function we will want to take the transpose of our data so we
analyze the foods.

``` r
#the transpose function swaps what information is stored in columns and rows
t(x)
```

              Cheese Carcass_meat  Other_meat  Fish Fats_and_oils  Sugars
    England      105           245         685  147            193    156
    Wales        103           227         803  160            235    175
    Scotland     103           242         750  122            184    147
    N.Ireland     66           267         586   93            209    139
              Fresh_potatoes  Fresh_Veg  Other_Veg  Processed_potatoes 
    England               720        253        488                 198
    Wales                 874        265        570                 203
    Scotland              566        171        418                 220
    N.Ireland            1033        143        355                 187
              Processed_Veg  Fresh_fruit  Cereals  Beverages Soft_drinks 
    England              360         1102     1472        57         1374
    Wales                365         1137     1582        73         1256
    Scotland             337          957     1462        53         1572
    N.Ireland            334          674     1494        47         1506
              Alcoholic_drinks  Confectionery 
    England                 375             54
    Wales                   475             64
    Scotland                458             62
    N.Ireland               135             41

``` r
pca <- prcomp( t(x) )
```

How many axis do we need to describe our data? This shows that PC1, PC2,
and PC3 (3 total axis) are sufficient to describe our data very well!

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure:

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c("orange", "red", "blue", "darkgreen"))
```

![](class07_files/figure-commonmark/unnamed-chunk-31-1.png)

Finally, let’s plot the variable ““loadings” i.e. how the original
variables (the 17 foods) contribute to the PC1

``` r
ggplot(pca$rotation) + 
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](class07_files/figure-commonmark/unnamed-chunk-32-1.png)
