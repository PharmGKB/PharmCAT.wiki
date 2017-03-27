This will run the first half of the PharmCAT pipeline.  The results of the `NamedAlleleMatcher` should be fed to the [`Reporter`](Running-the-Reporter).

## Requirements

You will need [Java 1.8 or newer](http://www.oracle.com/technetwork/java/javase/downloads/index.html). This was developed and run on the official Oracle JDK.


## Building

If you checked out the repo, run:

```commandline
> ./gradlew shadowJar
```

This will build a fat jar in `build/libs`.


## Running

From the command line:

```commandline
> java -cp build/libs/pharmcat-*-all.jar org.pharmgkb.pharmcat.haplotype.NamedAlleleMatcher -vcf <vcf_file> -html <html_file>
```

Where:

* __-vcf__ `<sample_file>` = __required__, sample VCF file
* __-html__ `<html_file>` = __optional__, the HTML file to write the results to
* __-json__ `<json_file>` = __optional__, the JSON file to write the results to


#### Custom Data

PharmCAT includes the raw data it relies on.  However, you can change this by using the following arguments:

* __-d__ `<definitions_dir>` = _optional_, a directory containing allele definitions to use instead of the default packaged allele definitions
