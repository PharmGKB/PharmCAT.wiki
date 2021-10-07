## Build Requirements

### Java

The PharmCAT application is written in Java and was developed and tested with [OpenJDK 14](https://adoptopenjdk.net). 
PharmCAT is not guaranteed to work with other versions or implementations of Java.

You will need to install [OpenJDK](https://adoptopenjdk.net) to compile and run PharmCAT. This was tested and will run 
with Java 14 but may also run with newer versions as well. 

### Gradle

We use [Gradle](https://gradle.org) to compile PharmCAT. The repo comes with gradle wrapper scripts (i.e. gradlew and 
gradlew.bat), you are not required to install it separately.


## Build Commands

To build the PharmCAT jar that contains all dependencies:

```shell
> ./gradlew shadowJar
```

This will put a new JAR file in the `build/libs` directory with the current version number in the filename.


## Development

This section is only applicable to the maintainers/contributors of this repo. If you are just looking to run PharmCAT, 
you can safely ignore this. 

### Updating data

To update the data PharmCAT relies on:

```shell
> make updateData
```

Non-developers can download the latest version of the data on the [Releases page](https://github.com/PharmGKB/PharmCAT/releases).

### Releasing

To build the PharmCAT distribution packages:

```shell
> ./gradlew assemble
```
