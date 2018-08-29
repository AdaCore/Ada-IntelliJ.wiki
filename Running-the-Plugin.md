* [Using Gradle (recommended)](#using-gradle-recommended)
* [Installing the Plugin from Disk](#installing-the-plugin-from-disk)
* [Notes](#notes)

There are currently two ways to run the plugin in an IntelliJ IDE.

## Using Gradle (recommended)

This is the easier and recommended method as it does not require any additional installation, not even an IntelliJ IDE! The [gradle](https://gradle.org/) wrapper takes care of fetching all the dependencies, including an appropriate version of IntelliJ IDEA, and running it in a sandboxed environment with the plugin installed.

Even though the plugin should in general never affect the configuration of the IDE instance in which it is installed, this may still happen due to a bug that might appear during the development phase, which is why this method is recommended as it does not involve installing the plugin to your IDE installation. If however you wish to try the plugin without giving up all your IDE configurations, or you wish to try it on an IntelliJ IDE other than IDEA, then you may proceed with [Installing the Plugin from Disk](#installing-the-plugin-from-disk) at your own risk.

### Steps

1. Clone and move into the project:

```
git clone https://github.com/AdaCore/Ada-IntelliJ.git
cd Ada-IntelliJ
```

Alternatively, you may [download the source code of the master branch](https://github.com/AdaCore/Ada-IntelliJ/archive/master.zip) as a zip archive and extract it:

```
unzip Ada-IntelliJ-master.zip
cd Ada-IntelliJ-master
```

2. Run the gradle wrapper script with the task `runIde`:

```
# Linux/macOS
./gradlew runIde
```
```
@REM Windows
gradlew.bat runIde
```

That's it! If all goes well, IntelliJ IDEA should start with the plugin installed.

## Installing the Plugin from Disk

This method requires building the project with gradle before installing it to an IntelliJ IDE.

### Steps

1. Start with step 1 from method [Using Gradle (recommended)](#using-gradle-recommended)

2. Run the gradle wrapper script with the task `buildPlugin`:

```
# Linux/macOS
./gradlew buildPlugin
```
```
@REM Windows
gradlew.bat buildPlugin
```

Make sure that the build was seccussful.

3. Open the IntelliJ IDE of your choice and go to `File | Settings | Plugins` and click on `Install plugin from disk...`

4. In the file chooser that opens up, navigate to the directory of the cloned/extracted Ada-IntelliJ repo, then from there navigate into `build > distributions` and choose the zip archive named `Ada-IntelliJ-<version>.zip` (if the `distributions` directory does not exist than the build in step 2 was probably unsuccessful)

5. Finally, in the `Plugins` tab of the `Settings` window, click on `Restart <IDE name>`

If all goes well, your IDE should restart with the plugin installed.

## Notes

Note that gradle tasks can also be run from within IntelliJ IDEA's gradle plugin interface.
