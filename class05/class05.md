# Class05: Data Visualization with ggplot
Vesta Baumgartner (TSN 200477701)

- [Background](#background)
  - [Comparing base graphics with
    ggplot](#comparing-base-graphics-with-ggplot)
- [Gene Expression Plot](#gene-expression-plot)
- [The GapMinder data](#the-gapminder-data)

## Background

Today we are going to learn all about the **ggplot** package in R.

There are tons of graphics packages in R. These include “base R
graphics” (like the `plot()` function we used last day) and add on
packages like **ggplot**.

### Comparing base graphics with ggplot

We can use the in-built data frame `cars` to play with plotting:

``` r
head(cars)
```

      speed dist
    1     4    2
    2     4   10
    3     7    4
    4     7   22
    5     8   16
    6     9   10

``` r
plot(cars)
```

![](class05_files/figure-commonmark/unnamed-chunk-2-1.png)

Now with ggplot: First I need to install the package with
`install.packages()`

> I do not want to run `install.packages("ggplot")` in my quarto
> document as a codechunk as this will result in re-installing the
> package every time I render my report.

Everytime i want to use a function from a given package, I need to load
it up with a `library()` call:

``` r
library(ggplot2)
ggplot(cars)
```

![](class05_files/figure-commonmark/unnamed-chunk-3-1.png)

Every ggplot needs at least 3 things:

- the **data** (data.frame we want to plot from)
- the **aesthetics** (how the columns of the data map to the plot)
- the **geom** (how you want the plot drawn, points, lines, etc.)

``` r
ggplot(data=cars) + 
  aes(x=speed, y=dist) +
  geom_point() +
  geom_smooth(method='lm') +
  theme_bw() +
  labs(x="Speed (MPH)",
       y="Stopping Distance (ft)",
       title="Silly Plot of Stopping Distances")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-4-1.png)

ggplot takes a few more lines to get started compared to base R (need to
specify the data, aesthetic, and geometry), but it’s more easily
customizable down the line.

## Gene Expression Plot

Read the data from online:

``` r
url <- "https://bioboot.github.io/bimm143_S20/class-material/up_down_expression.txt"
genes <- read.delim(url)
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

``` r
ggplot(genes) +
  aes(x=Condition1, y=Condition2, col=State) +
  geom_point()
```

![](class05_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q. How many genes are in this dataset?

``` r
nrow(genes)
```

    [1] 5196

> Q. How many are “up” regulated? We can find this two ways: first by
> making a table, then by summing

``` r
table(genes$State)
```

          down unchanging         up 
            72       4997        127 

``` r
sum( genes$State == "up")
```

    [1] 127

> Q. what percentage of genes are “down” regulated?

``` r
n.down <- sum( genes$State == "down")
n.total <- nrow(genes)

ans <- round( n.down/n.total *100, 4)
ans
```

    [1] 1.3857

The percentage of down genes is 1.3857 % and that is shown in colors
here…

``` r
ggplot(genes) +
  aes(x=Condition1, y=Condition2, col=State) +
  geom_point() +
  scale_colour_manual( values=c("blue", "gray", "red") )
```

![](class05_files/figure-commonmark/unnamed-chunk-11-1.png)

> change the labels and while we’re at it, we’ll assign the plot to an
> object so it’s easier to make small adjustments.

``` r
myplot <- ggplot(genes) +
  aes(x=Condition1, y=Condition2, col=State) +
  geom_point() +
  scale_colour_manual( values=c("blue", "gray", "red") ) +
  labs(title="Gene Expression Changes Upon Drug Treatment",
       x="Control (no drug) ",
       y="Drug Treatment")

myplot
```

![](class05_files/figure-commonmark/unnamed-chunk-12-1.png)

We can install extra packages with `install.packages()` like theme
packages for spongebob colors or more useful ones like **patchwork** for
combining plots:

``` r
library(patchwork)

# Setup some example plots 
p1 <- ggplot(mtcars) + geom_point(aes(mpg, disp))
p2 <- ggplot(mtcars) + geom_boxplot(aes(gear, disp, group = gear))
p3 <- ggplot(mtcars) + geom_smooth(aes(disp, qsec))
p4 <- ggplot(mtcars) + geom_bar(aes(carb))

# Use patchwork to combine them here:
(p1 | p2 | p3) /
      p4
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-13-1.png)

``` r
myplot +
    facet_wrap(~State)
```

![](class05_files/figure-commonmark/unnamed-chunk-14-1.png)

## The GapMinder data

The gapminder dataset is rather famous and has lots of stuff we can
plot.

``` r
# File location online
url <- "https://raw.githubusercontent.com/jennybc/gapminder/master/inst/extdata/gapminder.tsv"

gapminder <- read.delim(url)
```

Have a wee peak:

``` r
head(gapminder)
```

          country continent year lifeExp      pop gdpPercap
    1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    6 Afghanistan      Asia 1977  38.438 14880372  786.1134

> Q. How many data entries are there in this dataset?

``` r
nrow(gapminder)
```

    [1] 1704

> Q. How many countries are in this dataset?

``` r
length(unique(gapminder$country))
```

    [1] 142

> Q. Plot life expectancy against GDP of population

``` r
ggplot(gapminder) +
  aes(gdpPercap, lifeExp) +
  geom_point(alpha=0.2)
```

![](class05_files/figure-commonmark/unnamed-chunk-19-1.png)

Add some color…

``` r
ggplot(gapminder) +
  aes(gdpPercap, lifeExp, col=continent) +
  geom_point() +
  facet_wrap(~continent)
```

![](class05_files/figure-commonmark/unnamed-chunk-20-1.png)

Histograms of

``` r
ggplot(gapminder)+
  aes(lifeExp, fill=continent)+
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class05_files/figure-commonmark/unnamed-chunk-21-1.png)

Make it a boxplot:

``` r
ggplot(gapminder)+
  aes(x=lifeExp, continent, fill=continent)+
  geom_boxplot()
```

![](class05_files/figure-commonmark/unnamed-chunk-22-1.png)
