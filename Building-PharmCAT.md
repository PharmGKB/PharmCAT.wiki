## Java

The PharmCAT application is written in Java and was developed and tested in Oracle Java SE 8. PharmCAT is not guaranteed to work with other versions or implementations of Java.

You will need to install the current Java SE JDK 8 to build PharmCAT.


## Gradle

You will also need to have [Gradle](https://gradle.org) installed to compile PharmCAT.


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
> gradle extractPositions
> gradle extractIntervals
```
