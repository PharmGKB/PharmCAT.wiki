From the command line:

```commandline
> java org.pharmgkb.pharmcat.haplotype.Haplotyper -in <definition_dir> -vcf <vcf_file> -html <html_file>
```

Where:

* `definition_dir` is the directory where all the definitions are in
* `vcf_file` is the VCF file to call
* `html_file` is the HTML file to write the results to

You latest allele definitions for the `Haplotyper` can be found at https://github.com/PharmGKB/cpic-data/tree/master/generatedDefinitions.

You can grab a zip of the entire `cpic-data` repository at https://github.com/PharmGKB/cpic-data/releases.  Download and uncompress the archive and point `definition_dir` to the `generatedDefinitions` subdirectory from the archive.
