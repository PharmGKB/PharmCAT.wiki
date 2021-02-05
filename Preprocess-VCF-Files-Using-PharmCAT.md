# Still under development. Scripts and functions are not associated with any PharmCAT release yet.


# Purpose

 PharmCAT provides a tool to preprocess and prepare VCF files for the [PharmCAT](http://pharmcat.org/).


# Overview

The preprocessing steps of VCF files and features of the tool are the following:
1. Automatically download the necessary Human Reference Genome Sequence fasta and index files from the NIH FTP site if files are not provided.
2. VCF normalization, i.e., a standardization process that turns VCF into a parsimonious, left-aligned variant representation format (as discussed in [Unified Representation of Genetic Variants](https://doi.org/10.1093/bioinformatics/btv112) by Tan, Abecasis, and Kang)
3. Reconstruction of multiallelic variant representation format
4. Preparation of PharmCAT-ready, single-sample VCF file(s)
5. Reporting of missing pharmacogenomics core allele defining positions (pending: further instructions for dealing with missing genotype information)

Two types of **output** are availble from the PharmCAT VCF preprocessing tool
1. One or more PharmCAT-ready, single-sample VCF file(s)
2. A report of missing pharmacogenomics core allele defining positions from user's input

# How to run the PharmCAT VCF preprocessing tool

## Prerequisite

We assume that the input VCF files are prepared following the [Variant Call Format (VCF) Version >= 4.1](https://samtools.github.io/hts-specs/VCFv4.2.pdf).

To run the tool, you need to download the following bioinformatic tools:
* [bcftools v1.11](http://www.htslib.org/download/)
* [htslib v1.11](http://www.htslib.org/download/)

We assume a working python3 installation with necessary dependencies:
(TBD)

## Command line

To normalize and prepare a VCF file (single or multiple samples) for the PharmCAT, run the following code substituted with proper arguments/inputs:

```
python3 PharmCAT_VCF_Preprocess.py \
--input_vcf path/compressed_vcf.vcf.gz \
--ref_seq /path/to/reference/human/genome/sequence/grch38 \
--rename_chrs /path/to/chr_rename_map.txt \
--ref_pgx_vcf /path/to/pharmcat.v0.7.1.vcf.gz \
--path_to_bcftools /path/to/executable/bcftools \
--path_to_tabix /path/to/executable/tabix \
--output_folder /folder/to/output/vcf \
--output_prefix pharmcat_ready_vcf_prefix
```

**Mandatory** input argument:
* `--input_vcf`  An input VCF file with one or multiple samples from `/path/to/vcf/file`. The input VCF has to be a bgzip compressed VCF file ended with ".vcf.gz".
- `--ref_pgx_vcf`  A file of PGx core allele defining variants used by the PharmCAT in VCF format from /path/to/ref/pgx/vcf. This file is available from the [PharmCAT GitHub release statement](https://github.com/PharmGKB/PharmCAT/releases) via this [download link](https://github.com/PharmGKB/PharmCAT/releases/download/v0.7.1/pharmcat.v0.7.1.vcf.gz). However, there is currently a minor error in the PharmCAT PGx core allele defining VCF. See **Notes** for how to fix this minor error.
* `--rename_chrs`  A chromosome renaming file from `/path/to/chr_rename_map.txt`. The file should have two columns, old chr names and new chr names, separated by white spaces. This file is available under the PharmCAT `src/scripts` folder


**Optional** input arguments or files
* `--ref_seq`  The fasta file of [Genome Reference Consortium Human Build 38 patch release 13 (GRCh38.p13)](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.39/) from `/path/to/grch38`. The fasta file has to be decompressed and indexed (.fai). These mandatory files will be automatically downloaded (~1GB) from the NIH FTP site to the current working directory if not provided by user (see **Notes** for details).
* `--path_to_bcftools`  Bcftools must be installed. This argument is optional if users can invoke bcftools directly using the command line `bcftools <commands>`. Alternatively, users can download and unpack [bcftools](http://www.htslib.org/download/) and provide the path to the executable bcftools program as `/path/to/executable/bcftools`.
* `--path_to_tabix` Similar to bcftools, Tabix must be installed. Tabix is a part of the [htslib](http://www.htslib.org/download/). If users cannot directly invoke tabix using the command line `tabix <commands>`, the alternative is to download and unpack [htslib](http://www.htslib.org/download/) and provide the path to the executable tabix program as `/path/to/executable/tabix` that is under the htslib program folder.
* `--output_folder`  Output a compressed PharmCAT VCF file to /path/to/output/pharmcat/vcf. Default is the current working directory.
* `--output_prefix`  Prefix of the output VCF files. Default is `pharmcat_ready_vcf`.
    1. `≥` 1 PharmCAT-ready VCF file(s) will be suffixed with "<sample_ID>.vcf.gz", for example, `pharmcat_ready_vcf.<sample_ID>.vcf.gz`.
    2. The report of missing PGx positions will be suffixed with ".missing_pgx_var.vcf.gz", for example `pharmcat_ready_vcf.missing_pgx_var.vcf.gz`.


# Tutorial
Here is an exemplary single-sample input VCF file. Note, PharmCAT VCF preprocessing tool can handle multi-sample VCF files, but we are using a single-sample VCF file for the purpose of tutorial.

```
# A proper bgzip compressed VCF file ending with a suffix '.vcf.gz'
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  SAMPLE_1
2       233760233       .       C       CAT     .       PASS    .       GT      1/0
2       233760233       .       CAT     C       .       PASS    .       GT      0/0
2       233760233       .       C       CATAT   .       PASS    .       GT      0/1
7       117548628       .       GTTTTTTTA       GTTTTTA .       PASS    .       GT      0/1
7       117548628       .       GTT     G       .       PASS    .       GT      0/1
```

There should be at least two output VCF files in this case. One is a PharmCAT-ready VCF file or more based on the user's input VCF named 'pharmcat_ready_vcf_prefix.Sample_1.vcf.gz'.

```
# A PharmCAT-ready VCF output from the PharmCAT VCF preprocessing tool
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  PharmCAT
chr2    233760233       .       CAT     CATAT,C,CATATAT .       PASS    .   GT      1/3
chr7    117548628       .       GTT     G       .       PASS    .       GT      0/1
```

And the other is a report of missing allele defining positions that PharmCAT expects to read in the format of VCF.

```
# A report of missing PGx allele defining positions from user's input
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  PharmCAT
chr1    97078987        rs114096998     G       .       .       PASS    PX      GT      0/0
chr1    97078993        rs148799944     C       .       .       PASS    PX      GT      0/0
chr1    97079005        rs140114515     C       .       .       PASS    PX      GT      0/0
chr1    97079071        rs1801268       C       A       .       PASS    PX=DPYD:Reference[10]isC,DPYD:c.2983G>T[1]isA   GT      0/0
chr1    97079076        rs139459586     A       .       .       PASS    PX      GT      0/0
<truncated>
```

## Notes

### 1. The Human Reference Genome assembly **GRCh38.p13**
Till Jan 2021, The latest Human Reference Genome assembly is **GRCh38.p13** which is accessible through the [NCBI RefSeq FTP site](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/). Please download the sequence and the index file:
    1. [The GCA 000001405.15 GRCh38](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz) indexed by the default samtools command.
    2. [The GCA 000001405.15 GRCh38 index file](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.fai) generated by the default samtools command.

For more information of the GRCh38.p13, please refer to the [pertinent NCBI Assembly Website](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.39). Download and preparation of the human reference genome followed [this blog](http://lh3.github.io/2017/11/13/which-human-reference-genome-to-use).

### 2. Fixing the typo in the pharmcat.v0.7.1.vcf.gz
1. Download the file `pharmcat.v0.7.1.vcf.gz` to a desired path.
2. Decompress the VCF file by double-clicking the compressed file or running `gunzip pharmcat.v0.7.1.vcf.gz` in a terminal.
3. Open the file using a text editor either using GUI or through a terminal `vi pharmcat.v0.7.1.vcf`.
4. In line 98 for `rs72549309`, correct the REF allele at the forth column from `AATGA` to `AAGTA`.
5. Save the change.
6. Compress the VCF using bgzip in a terminal `bgzip pharmcat.v0.7.1.vcf`. If you want to keep the uncompressed version, run `bgzip -c pharmcat.v0.7.1.vcf > pharmcat.v0.7.1.vcf.gz` instead.



