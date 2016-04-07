These are some conventions and definitions that this project will use to help narrow the scope of work. These points may change so keep watching this space for modifications and  new conventions (version control is your friend here).


## Conventions

1. We are targeting the GRCh37 assembly, specifically we will use [GRCh37.p13](http://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.25). We will leftover GRCh38 positions when necessary
2. All code will rely on a unix-ish environment (e.g. bash, tcsh, zsh, etc...) for building and running. Windows users will want to use [Cygwin](http://cygwin.com), OS X users are fine in the Terminal.
3. We will be using the [CPIC definitions](https://github.com/PharmGKB/cpic-data) for haplotypes as published in CPIC literature.


## Definitions

### "Haplotype can be called with exome only"

Some haplotypes may be labeled that exome data is sufficient for it to be called. We define this as all locations used to define the haplotypes are either in an exon or within **10bp** of an exon.