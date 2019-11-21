This will run the entire PharmCAT tool.

## Requirements

You will need [Java 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html). This was developed and run on the official Oracle JDK.

You can either build a fresh copy of the Jar file yourself or download a pre-compiled Jar file from our [releases page](https://github.com/PharmGKB/PharmCAT/releases/).

## Building (optional)

You will need to have [Gradle](https://gradle.org) installed to compile PharmCAT.

Checkout the repo and from the base repo directory run:

```commandline
> ./gradlew shadowJar
```

This will build a "fat" jar with bundled dependencies in `build/libs`. You can use this jar file in the following section.

For more information on building PharmCAT, check [Building PharmCAT](Building-PharmCAT).


## Running

From the command line:

```commandline
> java -jar <path_to_jar_file> -vcf <sample_file> -o <output_dir>
```

_note:_ the `*` is not literal above, it's used in place of whatever version of PharmCAT you want to run. For example, a specific version could be [pharmcat-0.2.0-all.jar](https://github.com/PharmGKB/PharmCAT/releases/tag/v0.2.0).

Where:

* __-jar__ `<path_to_jar_file>` = __required__, the compiled PharmCAT Jar file
* __-vcf__ `<sample_file>` = __required__, sample VCF file
* __-o__ `<output_dir>` = __required__, diretory path to write result files to
* __-f__ `<output_name>` = _optional_, a base filename to use for output files (e.g. `<output_name>.html`)
* __-a__ `<outside_call_file>` = _optional_, gene call TSV file from the an outside tool (like Astrolabe)
* __-k__ = _optional_, keep the interim output files from the NamedAlleleMatcher
* __-j__ = _optional_, file path to write JSON version of report data to


:warning: Please make sure the VCF file complies with PharmCAT's [VCF requirements](VCF-Requirements).



#### Custom Data

PharmCAT includes the raw data it relies on.  However, you can change this by using the following arguments:

* __-g__ `<guidelines_dir>` = _optional_, directory containing JSON files of dosing guidelines instead of the default packaged guidelines
* __-na__ `<definitions_dir>` = _optional_, a directory containing allele definitions to use instead of the default packaged allele definitions

The latest version of the dosing guideline annotations can be [downloaded from PharmGKB](https://www.pharmgkb.org/downloads).
