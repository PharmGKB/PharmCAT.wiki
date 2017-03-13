## Building

If you checked out the repo, run:

```commandline
> ./gradlew shadowJar
```

This will build a fat jar in `build/libs`.


## Running

From the command line:

```commandline
> java -cp build/libs/pharmcat-*-all.jar org.pharmgkb.pharmcat.PharmCAT -s <sample_file> -n <guideline_annotations_dir> -o <output_dir>
```

Where:

 * __-s__ `<sample_file>` = __required__, sample VCF file
 * __-n__ `<annotations_dir>` = __required__, directory containing JSON files of dosing guidelines
 * __-o__ `<output_dir>` = __required__, diretory path to write result files to
 * __-f__ `<output_name>` = _optional_, a name to use for output files (e.g. `<output_name>.html`)
 * __-l__ `<alleles_dir>` = _optional_, a directory containing allele definitions to use _instead of_ the default packaged allele definitions
 * __-a__ `<astrolabe_file>` = _optional_, gene call TSV file from the Astrolabe tool
 * __-k__ = _optional_, keep the interim output files from the NamedAlleleMatcher


## Inputs

The latest dosing guideline definitions for the `annotations_dir` parameter can be found at [https://www.pharmgkb.org/downloads](https://www.pharmgkb.org/downloads) as `dosingGuidelines.json.zip`.
