
# File Formats

There are several data sources involved in this analysis.

## Transcriptome Models SQLite Files

Transcriptome models are stored in sqlite3 files. At the moment of this writing, the supported sqlite file format is:

```
#weight table
CREATE TABLE weights (rsid TEXT, gene TEXT, weight DOUBLE, ref_allele CHARACTER, eff_allele CHARACTER, pval DOUBLE, N INTEGER, cis INTEGER);
CREATE INDEX weights_rsid ON weights (rsid);
CREATE INDEX weights_gene ON weights (gene);
CREATE INDEX weights_rsid_gene ON weights (rsid, gene);
```

```
CREATE TABLE extra (gene TEXT, R2 DOUBLE,  `n.snps` INTEGER);
CREATE INDEX extra_gene ON extra (gene);
```


## "PrediXcan" format dosage files

Individual dosage data is stored in headerless, gzip-compressed text files. Each line looks like:

```
#chromosome number #rsid      #position #ref allele #effect allele #allele frequency    #sample individual dosage,
chr1               rs10399749 55299     C           T              0.16430              [...]
```
Where **[...]** denotes the allele dosage, one entry for individual, values in *{0, 1, 2}*

The files are to be accompanied by a "samples file" which contains individual id's, one id per row.

## Phenotype file

Predicted gene expression will be compared to the phenotype values.

Phenotype information is taken from [GEUVADIS](http://www.geuvadis.org/) files, such as *GD462.GeneQuantRPKM.50FN.samplename.resk10.txt*. Any file adhering to that format will do:

```
TargetID          Gene_Symbol        Chr     Coord     HG00096   HG00097 [...]
ENSG00000152931.6 ENSG00000152931.6  5       59783540  0.101857  0.07810 [...]
ENSG00000183696.9 ENSG00000183696.9  7       48128225  8.183804  5.68691 [...]
```

## Genecode metadata

 For gene metadata such as name and Ensemble Id, information is taken from [Gencode](http://www.gencodegenes.org/releases/22.html)

This file format contains key-value pairs. For an example, see **gencode.v22.annotation.gtf**:

```
chr1    HAVANA  gene    11869   14409   .       +       .       gene_id "ENSG00000223972.5"; gene_type "transcribed_unprocessed_pseudogene"; gene_status "KNOWN"; gene_name "DDX11L1";  level 2; havana_gene "OTTHUMG00000000961.2";
chr1    HAVANA  transcript      11869   14409   .       +       .       gene_id "ENSG00000223972.5"; transcript_id "ENST00000456328.2"; gene_type "transcribed_unprocessed_pseudogene"; gene_status "KNOWN"; gene_name "DDX11L1"; transcript_type "processed_transcript"; transcript_status "KNOWN"; transcript_name "DDX11L1-002"; level 2; tag "basic"; transcript_support_level "1"; havana_gene "OTTHUMG00000000961.2"; havana_transcript "OTTHUMT00000362751.1";
```
## Output

The output of the process are PNG images containing the qq-plot of *R^2* (Pearson coefficient squared) of the linear regression between predicted gene expression and measured gene expression. This is done in *R* programming language, and the data frames are stored in the working folder.

