## Building

If you checked out the repo, run:

```commandline
> ./gradlew shadowJar
```

This will build a fat jar in `build/libs`.


## Running

From the command line:

```commandline
> java -cp build/libs/pharmcat-*-all.jar org.pharmgkb.pharmcat.haplotype.NamedAlleleMatcher -d <definition_dir> -vcf <vcf_file> -html <html_file>
```

Where:

* `definition_dir` is the directory containing all the allele definition JSON files
* `vcf_file` is the VCF file to call
* `html_file` is the HTML file to write the results to


## Inputs

The latest allele definitions for the `NamedAlleleMatcher` can be found at https://github.com/PharmGKB/cpic-data/tree/master/generatedDefinitions.

You can grab a zip of the entire `cpic-data` repository at https://github.com/PharmGKB/cpic-data/releases.  Download and uncompress the archive and point `definition_dir` to the `generatedDefinitions` subdirectory from the archive.
