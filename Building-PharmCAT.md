## Java

The PharmCAT application is written in Java and was developed and tested with [OpenJDK 11](https://adoptopenjdk.net). 
PharmCAT is not guaranteed to work with other versions or implementations of Java.

You will need to install [OpenJDK](https://adoptopenjdk.net) to compile and run PharmCAT. This was tested and will run 
with Java 11 but may also run with newer versions as well. 


## Gradle

We use [Gradle](https://gradle.org) to compile PharmCAT. The repo comes with gradle wrapper scripts (i.e. gradlew and 
gradlew.bat), you are not required to install it separately.


## Development

To update the data PharmCAT relies on:

```
> ./gradlew updateData
```

To run this successfully, you will need to have `pharmcat.properties` in your home directory with two properties set:

* `google.user` - a Google user id (e-mail) with access to the data
* `google.key` - the private key for the Google user with access to the data

These must be valid credentials to a [Google Service Account](https://developers.google.com/identity/protocols/OAuth2ServiceAccount) with permission to access the raw data.

Non-developers can download the latest version of the data on the [Releases page](https://github.com/PharmGKB/PharmCAT/releases).


## Releasing

To build the PharmCAT distribution packages:

```
> ./gradlew assemble
```

To build the PharmCAT fat/uber-jar:

```
> ./gradlew shadowJar
```

To build VCF file with all positions used to match alleles in PharmCAT and a text file of all intervals where genotypes are read from:

```shell
> ./gradlew extractPositions
> ./gradlew extractIntervals
```
