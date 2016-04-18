We are agnostic about the tools you use, but here are some tips on getting started with common tools:


* [Eclipse](#eclipse)
* [IntelliJ IDEA](#intellij-idea)



## Eclipse

Please make sure you install and use the [EditorConfig plugin](http://editorconfig.org/#download).

You should also change default output folder (`/bin`) to `/build/eclipse`.  Check out this [StackOverflow](http://stackoverflow.com/questions/3191693/how-do-i-change-a-java-projects-bin-folder-in-eclipse) on how to do so.



## IntelliJ IDEA

#### Setting Up

When you open the project in [IntelliJ IDEA](https://www.jetbrains.com/idea/), it should detect that there is an unlinked Gradle project.  Click on the option to _Import Gradle project_.

Make sure you enable the _Use auto-import_ setting.

All the other IDEA config files are already configured so that everyone should be able to start with the same baseline.

If IDEA asks you about using EditorConfig, just say no.  IDEA has better code style support and should already be configured to use the project default.
