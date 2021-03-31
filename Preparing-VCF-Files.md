The requirements for the VCF input file for PharmCAT are described in the VCF [requirement doc](VCF-Requirements). This document explores some reasoning behind those requirements and some specific examples of ways to fulfill them.

## Alignment to hg38:

PharmCAT requires vcf files aligned to GRCh38. Liftover can be problematic, due to ambiguity in positions, and also the fact that many tools won't update the genotype. For instance, if you use [CrossMap](http://crossmap.sourceforge.net/) it will update the position and reference nucleotides, however if the reference in now the same as alternate it will remove the variant from the file.  Likewise, [NCBI Remap](http://crossmap.sourceforge.net/) will not update genotypes, so even if the updated position means the variant should be called as 0/0 it will not be updated from 1/1.  Presently there are only a few positions where this matters, but this will need to be very carefully checked.  Currently we recommend aligning to grc38 from the very beginning - for example see our [pharmacogenomics NGS pipeline](https://github.com/PharmGKB/pgkb-ngs-pipeline).  


### Known issue with remapping

We have discovered another issue with NCBI remap, which is that some of the alternates can be lost following remap.  For instance:

```
Pre Liftover: 2	234668879	rs57191451	CAT	C,CATAT,CATATAT	0/3
Post Liftover:2	233760233	rs57191451	CAT	CATAT,CATATAT	0/3
```

We currently do not have a fix for this (NCBI have been contacted), so again you will have to check these sites carefully by hand.

### Liftover using the GATK

Here, we offer a GRCh37-toGRCh38 liftover example, which used the GATK LiftoverVcf tool on the UK Biobank genotype data in the GRCh37 coordinates. The GATK LiftoverVcf tool can update genomic coordinates. If the reference allele and alternative allele are swapped in the new genome build for a single nucleotide polymorphism (SNP) locus, the GATK LiftoverVcf can reverse-complement the SNP, update the relevant genotypes (GT), and correct AF-like INFO fields. Due to the length of the example, we host the [example with detailed explanations on the Google Drive](https://docs.google.com/document/d/15rxe0iG2kruEWsvBCLyNGof-YRo5T10zuQiBJkUbyJ0/edit?usp=sharing). 

To be noted, this shared example is not meant to be a comprehensive documentation of solutions to all liftover issues. Liftover may require additional data cleaning or preparation steps that are specific to your genomic data.

## PharmCAT expects 'chr' chromosome positions:

PharmCAT expects vcf files to begin with "chr".  If for some reason your reference does not have these they can be updated using the following unix command:

```
perl -pe '/^((?!^chr).)*$/ && s/^([^#])/chr$1/gsi' merged_output.vcf > merged_output.chrfixed.vcf
```


## All allele-defining positions needed, even if 0/0 or ./.

All positions that are used to define alleles in PharmCAT should be present in the VCF file you want to run through PharmCAT, even if they are 0/0 (reference) or ./. (missing). This is different from a typical vcf file which only usually contains variant sites.

PharmCAT needs this level specificity because reference and missing alleles are interpreted differently by the allele matcher. When positions are missing from the input the tool cannot make assumptions about whether that's because they are reference or missing.  

Missing positions can be added by the following way using the GATK 'EMIT_ALL_SITES', either during the pipeline, or after using:

```
java -jar GenomeAnalysisTK.jar -T HaplotypeCaller  \
     -R grc38.reference.fasta -I input.bam -o output.vcf \
     -L pharmcat_intervals.txt -glm BOTH --output_mode EMIT_ALL_SITES
```

The `pharmcat_intervals` text file is [included in the PharmCAT release package on GitHub](https://github.com/PharmGKB/PharmCAT/releases).

Alternately, the `pharmcat_intervals.txt` file can also be generated from the `ChromosomalIntervals` class in the main PharmCAT codebase.

```shell script
java -cp build/libs/pharmcat-*-all.jar \
    org.pharmgkb.pharmcat.definition.ChromosomalIntervals \
    -o /path/to/output_intervals.txt
```


## The filter "PASS" tag is not considered so all variants are used:

PharmCAT considers all variants in your file, even if they fail filters.  If you use a tool like VSQR you can use the following Perl one-liner to change the genotype to 0/0 if necessary:

```
perl -pe '/^((?!PASS).)*$/ && /^((?!0\/0).)*$/ && /^((?!0\|0).)*$/ && s/[0-9][\/|][0-9]/0|0/' merged_output.vcf > merged_output_pass.vcf
```


## Variant representation format:

Variant representation is an on-going problem in NGS ([related article](https://macarthurlab.org/2014/04/28/converting-genetic-variants-to-their-minimal-representation/)).  For example, the following vcf lines all specify the same variant with different formats:

```
chr7    117548628    .    GTTTTTTTA    GTTTTTA    .    PASS    CFTR:5T    GT    0/1
chr7    117548628    .    GTT     G    .    PASS    CFTR:5T    GT    0/1
chr7    117548628    .    G    .    .    PASS    CFTR:5T    GT    0/1
chr7    117548628    .    G(T)7A    G(T)5A    .    PASS    CFTR:5T    GT    0/1
```

Different NGS pipelines, the way files are created (for instance if a multisample file is split), and post-processing software tools all lead to these differences.   As PharmCAT is directly matching these strings to what is in the definition files this can cause problems. PharmCAT expects to find deletions as the ref="ATCT"  alt="A", rather than ref="TCT" alt=".".  Therefore you will need to replace all the deletions within in the file. If the ref is a single letter it means no variant was found, so it's safe to replace it with the appropriate nucleotide string.  We are currently experimenting with using [vcf-merge](https://vcftools.github.io/perl_module.html) to do this by matching the PharmCAT positions (in the form of a VCF file) with the input VCF:

```
vcf-merge sample.vcf pgx.vcf.gz > output.vcf
```

pgx.vcf.gz can be obtained from PharmCAT using the following command:

```
java -cp pharmcat-*-all.jar org.pharmgkb.pharmcat.definition.ExtractPositions -o pgx.vcf
    bgzip pgx.vcf && tabix -p vcf pgx.vcf.gz
    bcftools sort -o pgx_sorted.vcf.gz -O z pgx.vcf.gz && tabix -p vcf pgx_sorted.vcf.gz
```

You will need to check the output file manually to make sure the correct substitutions have been made. Currently we are still exploring the diversity of possible values in the indels and repeat regions. If you see something unusual please message us.
