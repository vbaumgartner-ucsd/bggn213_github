# Class 15: Essential UNIX for bioinformatics
Vesta Baumgartner (TSN 200477701)

cnano: a very basic text editor

commands for UNIX pwd: print working directory (dir) ls: list files and
dirs cd: change dir rm: remove (i.e. delete) cp: copy files or dirs ‘cp
SOURCE DESTINATION’ mv: move files or dirs ‘mv SOURCE DESTINATION’
(rename) less: view files (scrollable) q (quit/exitls ~/)

## Connect to the remove server.

KEY=/Users/vestabaumgartner/Downloads/bggn213_vesta_keypair.pem
SERVER=ubuntu@ec2-34-223-109-32.us-west-2.compute.amazonaws.com

The following commmands are done in the terminal:

ssh -i \$KEY \$SERVER

## Set up

Software update

In terminal enter, on AWS: sudo apt-get update sudo apt-get -y install
ncbi-blast+

Download sequences on AWS In terminal enter, on AWS: cd mkdir work cd
work

Check where you think you are using the Print working Directory Command
(pwd)

In terminal, on AWS, enter: pwd

use curl to download the files from NCBI In terminal: curl -O
https://ftp.ncbi.nlm.nih.gov/refseq/M_musculus/mRNA_Prot/mouse.1.protein.faa.gz

curl -O
https://ftp.ncbi.nlm.nih.gov/refseq/M_musculus/mRNA_Prot/mouse.2.protein.faa.gz

curl -O
https://ftp.ncbi.nlm.nih.gov/refseq/D_rerio/mRNA_Prot/zebrafish.1.protein.faa.gz

On AWS, you should see three files. You can check using:

in terminal on AWS: ls -l

Uncompress the files

In terminal on AWS: gunzip \*.faa.gz

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here?

The star character tells it to apply the unzip command to any files
ending in faa.gz

> Q2. How many sequences are in this mouse.1.protein.faa file?

In terminal on AWS: grep -c “\>” mouse.1.protein.faa

This counts the number of times “\>” is present in the files. Since it
appears once per sequences, we can count sequences this way.

Returned: 57055 sequences

In terminal on AWS: head -11 mouse.1.protein.faa \> mm-first.fa

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

The \>mm-first.fa part tells the command to write the output to a new
file called mm-first.fa. If you run the command without that part, it
will just display the first 11 lines of mouse.1.protein.faa in the
terminal instead of saving them to a new file.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

When you use ‘\>\>’ symbols, it appends the output to the file
mm-first.fa instead of overwriting it. If mm-first.fa already exists,
the new output will be added to the end of the file rather than
replacing its contents.

Now let’s BLAST these two sequences against the entire zebrafish protein
data set. First, we need to tell BLAST that the zebrafish sequences are
(a) a database, and (b) a protein database. That’s done by calling
makeblastdb:

In terminal, on AWS: makeblastdb -in zebrafish.1.protein.faa -dbtype
prot

## Running command line BLAST

Next, we call protein BLAST (blastp) to do the search: In terminal, on
AWS: blastp -query mm-first.fa -db zebrafish.1.protein.faa

This should run pretty quickly, but you’re going to get a lot of
output!! To save it to a file instead of watching it go past on the
screen, ask BLAST to save the output to a file that we’ll name
mm-first.x.zebrafish.txt: In terminal, on AWS: blastp -query mm-first.fa
-db zebrafish.1.protein.faa -out mm-first.x.zebrafish.txt

and then you can ‘page’ through this file at your leisure by typing:

On AWS less mm-first.x.zebrafish.txt

(Type spacebar to move down, and q to get out of paging mode.)

## Running more BLAST jobs

Let’s run some more sequences In terminal, on AWS: head -497
mouse.1.protein.faa \> mm-second.fa

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

In terminal, on AWS: grep -c “\>” mm-second.fa

95 sequences

Now run BLAST with this file as a query and the zebrafish database In
terminal, on AWS: blastp -query mm-second.fa -db zebrafish.1.protein.faa
-out mm-second.x.zebrafish.txt

This will compare roughly the first 80 sequences (you worked out the
exact number in Q5). You can look at the output file with: In terminal,
on AWS: less mm-second.x.zebrafish.txt

## Producing a TSV output

Last, but not least, let’s generate a more machine-readable version of
these results, feel free to add an appropriate -num_threads argument if
you think it is worth it: In terminal, on AWS: blastp -query
mm-second.fa -db zebrafish.1.protein.faa -out results.tsv -outfmt 6

#### start here again when done loading

Open the file with In terminal, on AWS: less results.tsv

## Transfer your results back to your computer

Open a new terminal on your LOCAL machine enter: cd ~/Desktop/class15 or
some other directory location that is useful to you

In your local terminal: \# Use YOUR key file and YOUR instance address,
e.g. KEY=~/Downloads/bioinf_bjgrant.pem
SERVER=ubuntu@ec2-54-200-207-12.us-west-2.compute.amazonaws.com

scp -i \$KEY \$SERVER:~/work/results.tsv .

## Analyze your results in R

read your TSV results results.tsv file into R

``` r
res <- read.delim("results.tsv", header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
```

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
#check the number of alignments by counting rows
nrow(res)
```

    [1] 52447

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

``` r
library(ggplot2)
ggplot(res, aes(x = bitscore)) +
  geom_histogram(binwidth = 10, fill = "lightblue", color = "black") +
  coord_cartesian(xlim = c(0, 500))
```

![](class15_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point(alpha = 0.3) +
  geom_smooth(method = "lm", se = FALSE)
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-5-1.png)

> Q9. Finally, generate the following plot with associated trend line?
> Hint: The “alignment length” is in the length column. You could also
> estimate it from qend - qstart; why are these two not quite the same?

Estimating the alignment length from qend - qstart is not quite the same
as alignment length because the alignment length includes gaps and
mismatches, while qend - qstart only measures the span of the query
sequence that is aligned. Therefore, the alignment length can be longer
than qend - qstart if there are gaps in the alignment.

``` r
ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", se = FALSE, color = "red") + 
  labs(x = "Percent Identity * Alignment Length", y = "Bit score") 
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
ggplot(res, aes(x = pident * length, y = evalue)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", se = FALSE, color = "red") + 
  labs(x = "Percent Identity * Alignment Length", y = "log(E-value)") +
  scale_y_log10()
```

    Warning in scale_y_log10(): log-10 transformation introduced infinite values.
    log-10 transformation introduced infinite values.

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](class15_files/figure-commonmark/unnamed-chunk-7-1.png)

We use log because it helps to visually spread out the points, allowing
us to compare strong hits from weak hits or very strong ones more
easily. We use -log because it flips values so that stronger hits (lower
e-values) are higher on the y-axis, which is more intuitive.

Compare to plotting e-values without log:

``` r
ggplot(res, aes(x = pident * length, y = evalue)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", se = FALSE, color = "red") + 
  labs(x = "Percent Identity * Alignment Length")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-8-1.png)
