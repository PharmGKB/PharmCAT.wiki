This will run the second half of the PharmCAT pipeline.  The results of the [`NamedAlleleMatcher`](Running-the-NamedAlleleMatcher) are required to run the `Reporter`.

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
> java -cp build/libs/pharmcat-*-all.jar org.pharmgkb.pharmcat.reporter.Reporter -c <call_file> -a <astrolabe_file> -o <output_html>
```

Where:

* __-c__ `<call_file>` = __required__, JSON result file from the `NamedAlleleMatcher`
* __-o__ `<output_html>` = __required__, file path to write HTML result to
* __-a__ `<astrolabe_file>` = _optional_, gene call TSV file from the Astrolabe tool


#### Custom Data

PharmCAT includes the raw data it relies on.  However, you can change this by using the following arguments:

* __-g__ `<guidelines_dir>` = _optional_, directory containing JSON files of dosing guidelines instead of the default packaged guidelines

The latest version of the dosing guideline annotations can be [downloaded from PharmGKB](https://www.pharmgkb.org/downloads).

Direct link: https://api.pharmgkb.org/v1/download/file/data/dosingGuidelines.json.zip?ref=pharmcat.
