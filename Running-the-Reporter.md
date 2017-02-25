## Building

If you checked out the repo, run:

```commandline
> ./gradlew shadowJar
```

This will build a fat jar in `build/libs`.


## Running

From the command line:

```commandline
> java -cp build/libs/pharmcat-*-all.jar org.pharmgkb.pharmcat.reporter.Reporter -d <annotations_dir> -c <call_file> -e <exceptions_file> -a <astrolabe_file> -o <output_html>
```

Where:

 * __-d__ `<annotations_dir>` = directory containing JSON files of dosing guidelines
 * __-c__ `<call_file>` = gene call result JSON file from the `NamedAlleleMatcher`
 * __-e__ `<exceptions_file>` = exceptions TSV file (pull from Google sheets)
 * __-a__ `<astrolabe_file>` = _optional_, gene call TSV file from the Astrolabe tool
 * __-o__ `<output_html>` = file path to write HTML result to


## Inputs

The latest dosing guideline definitions for the `annotations_dir` parameter can be found at https://www.pharmgkb.org/downloads as `dosingGuidelines.json.zip`.

The `exceptions_file` is pulled in by the `DefinitionsManager` class in this repo.
