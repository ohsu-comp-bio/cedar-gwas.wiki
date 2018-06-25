# PLINK Associations

## Convert Minimac3 VCF to PLINK
PLINK has its own file formats including: `.bim`, `.bed`, `.fam`. Note the `.bed` file is not the same as UCSC's BED format. Example conversion:

`plink --vcf [minimac3 vcf] --out [plink prefix]`


## Decide best association test
PLINK comes with its own suite of association tests to choose from, such as: Case/Control, Fisher's Exact Test, Cochran-Armitage test, linear/logistic models. Docs for [plink association tests](http://zzz.bwh.harvard.edu/plink/anal.shtml).

You can also write your own Rscript to perform a custom test. Example [here](https://github.com/ohsu-comp-bio/cedar-gwas/blob/master/scripts/Rplink.spearman.correlation.R). Docs for using the [PLINK Rplugin](http://zzz.bwh.harvard.edu/plink/rfunc.shtml#rfunc2).

## Run PLINK
To run a plink association test, you need the plink binary files, Rscript with chosen association test (optional), and a phenotype file (optional). The phenotype file contains 3 columns: Family ID, Individual ID, Phenotype. It's also a good idea to filter out variants that have a minor allele of less than 10% (`--maf 0.1`) and fail hardy-weinberg test (`--hwe 1e-8`).

Example Command:

`plink --bfile [prefix to plink files] --R Rplink.spearman.correlation.R --pheno [phenotype file] --maf 0.1 --hwe 1e-8 --nosex --out [prefix for output files] --noweb`
