## Building jar

To build the basic SnipSniper.jar the only thing you need is Java, for this we recommend atleast Java 8.

Download the GitHub Repo and import it, preferabely into an IDE like IntelliJ that supports Gradle.

Run the Gradle Build to build SnipSniper.

## Building Windows Portable/Installer

To build this Version of SnipSniper you need atleast a Version of Java of 14 or above, since we will use JPackage.

You can simply use the make.bat, which offers these commands:

- make clean - Removes the release folder
- make open - Opens the release folder
- make full - Creates all three versions of SnipSniper
- make portable - Creates the portable windows version of SnipSniper 
- make installer - Creates the windows installer for SnipSniper
- make jar - Copies the jar from the gradle build directory