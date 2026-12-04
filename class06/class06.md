# Class 06: R function
Vesta Baumgartner (TSN 200477701)

## Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)
- input *arguments* (one or more comma separated inputs) -the *body*
  (the lines of R code that do the work of the function)

## A first function

Let’s write a function to add some numbers

``` r
add <- function(x, y=0) {
  x + y
}
```

We can test it out

``` r
add(x=1, y=100)
```

    [1] 101

``` r
add(c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have a default fall back value that is used if the user does not supply
one (like our `y` input above).

what if I wanted to run our `add()` function on three inputs?

``` r
add <- function(x, y=0, z){
  x + y + z
}
```

``` r
add(1, 100, 10)
```

    [1] 111

**Side note**: R has the ability to take any number of inputs that you
don’t have to spell out like out `x`, `y` and `z` via `...` called
“dots” or “elipses” input argument.

We can explicitly output or **return** a value from a function with the
special function `return()`. It is often a good idea to use this even
though we might not need it.

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences of a user
specified length.

A useful function to get us started here is the base R `sample()`
function.

``` r
sample(x=1:10, size=1)
```

    [1] 2

Let’s make a random di-nucleotide sequence

``` r
sample(c("A", "C", "T", "G"), size = 5, replace = TRUE)
```

    [1] "T" "T" "T" "G" "T"

This is our working “snippet” of code that does what we want so let’s
make it a function.

``` r
generate_DNA <- function(seqlength=25) {
  sample(c("A", "C", "T", "G"), size = seqlength, replace = TRUE)  
}
```

Now we can call the function using the default settings where size is
set to 25

``` r
generate_DNA()
```

     [1] "T" "A" "C" "A" "T" "A" "G" "G" "C" "G" "C" "G" "C" "A" "A" "A" "A" "G" "C"
    [20] "G" "T" "G" "G" "A" "C"

we can also call the function using specified settings

``` r
generate_DNA(6)
```

    [1] "A" "G" "A" "C" "A" "C"

### Optional format switch

At the minute our lovely function returns sequences like this “G” “G”
“T” “G” “G” “T” i.d. a multi element character vector with one
nucleotide per element of the vector.

We might want it to look like this “GGTGGT”, which likely will be more
useful.

A base R function that might help us here is `paste()`

``` r
paste( c("A", "C", "T", "G"), collapse = "")
```

    [1] "ACTG"

``` r
generate_DNA <- function(seqlength=25) {
  n <- sample(c("A", "C", "T", "G"), size = seqlength, replace = TRUE)
  paste(n, collapse="")
}
```

``` r
generate_DNA()
```

    [1] "CGCGCTAAACGTTTCGTAGCACAAA"

We want to allow the user to pick the format, for this we can use a
TRUE/FALSE kind of input argument…

``` r
generate_DNA <- function(seqlength=25, fasta=TRUE) {
  
  n <- sample(c("A", "C", "T", "G"), size = seqlength, replace = TRUE)
  cat("Hello...")
  
  if(fasta) {
    cat("...is it me you're looking for...")
    paste(n, collapse="")
  }
  return(n)
}
```

Because “is it me you’re looking for” is behind an **if statement**, it
will only print when TRUE. “Hello” prints no matter what because it is
not behind an if statement

``` r
generate_DNA(6, fasta=TRUE)
```

    Hello......is it me you're looking for...

    [1] "G" "G" "C" "A" "G" "C"

``` r
x <- generate_DNA(6, fasta=FALSE)
```

    Hello...

We want FASTA format like the rest of hte world uses. It should look
like: \>len6 AGTCAT

``` r
generate_DNA <- function(seqlength=25, fasta=TRUE) {
  
  n <- sample(c("A", "C", "T", "G"), size = seqlength, replace = TRUE)
  
  if(fasta) {
    id <- paste(">len", seqlength, sep = "")
    n <- paste(n, collapse="")
    
    cat(id, n, sep = "\n")
  }
  return(n)
}
```

``` r
x <- generate_DNA(6)
```

    >len6
    TGGTGC

## A protein sequence generator

> Q. Write a function called `generate_protein()` that makes random
> peptide sequences of a user specified length in FASTA format.

aa_vector \<- c(“A”, “R”, “N”, “D”, “C”, “E”, “Q”, “G”, “H”, “I”, “L”,
“K”, “M”, “F”, “P”, “S”, “T”, “W”, “Y”, “V”)

``` r
generate_protein <- function(seqlength=25, fasta=TRUE) {
  
  n <- sample(c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I",
                   "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V"), size = seqlength, replace = TRUE)
  
  if(fasta) {
    id <- paste(">len", seqlength, sep = "")
    n <- paste(n, collapse="")
    
    cat(id, n, sep = "\n")
  }
  return(n)
}
```

> Q. Use your new `generate_protein()` function to make a series of
> random protein sequences ranging from 6 to 13 amino acids in length

``` r
x <- generate_protein(6)
```

    >len6
    WHLWCH

``` r
x<- generate_protein(7)
```

    >len7
    WRDRRYN

``` r
x<- generate_protein(8)
```

    >len8
    HRDWQNAL

``` r
for(i in 6:13) {
  x <- generate_protein(i)
}
```

    >len6
    RQANMM
    >len7
    CKSLMSP
    >len8
    MNKGMSPC
    >len9
    IWENYLVYK
    >len10
    IYGNDLFQKP
    >len11
    ESFVWFFFDMH
    >len12
    FARDLCAAMARF
    >len13
    KRHCVHRYSHPDV

Another very R specific way to do this is with the `sapply()` function.

``` r
sapply(6:13, generate_protein)
```

    >len6
    HCTLWS
    >len7
    KSVCKSC
    >len8
    KLHCQDEK
    >len9
    PPEEHPTGL
    >len10
    WWCMIYTYHT
    >len11
    AYHYLTLEVQM
    >len12
    EDTFWMSDYWKH
    >len13
    HCNEIIATFDWWF

    [1] "HCTLWS"        "KSVCKSC"       "KLHCQDEK"      "PPEEHPTGL"    
    [5] "WWCMIYTYHT"    "AYHYLTLEVQM"   "EDTFWMSDYWKH"  "HCNEIIATFDWWF"

> Q. Are these sequences unique in Nature? To test this, we will BLASTp
> all of them against the NR database.

| length | %Cov | %Ide | Unique |
|--------|------|------|--------|
| 6      | 100  | 100  | NO     |
| 7      | 100  | 100  | NO     |
| 8      | 100  | 87   | YES    |
| 9      | 100  | 88   | YES    |
| 10     | 100  | 90   | YES    |
| 11     | 100  | 81   | YES    |

## Connecting our practice to immunology

> Q(5). At which sequence length do your randomly generated peptides
> start to look “unique in nature”?

1)  At 8 amino acids in length for my sequence. For many of my
    classmates’ sequences, it was 9 amino acids in length.
2)  The likelihood of a match between two random short peptides is more
    likely than a random match between two long peptides. This is
    because the probability of randomly getting a match is dependent on
    the peptide length (20^L) and the size of the known protein
    universe. With every additional peptide added to a sequence, the
    likelihood of a match with a known protein decreases x20-fold.

> Q(6). Connect your findings to immunology

When peptides get longer, the likelihood that they start looking unique
increases. The transition where two random sequences looks unique from
each other happens between 8-9 amino acids. MHC Class II molecules on
the surface of antigen-presenting cells take advantage of this fact by
binding peptides that are 8-9 amino acids long, the length where they
will be able to accurately identify unique sequences.
