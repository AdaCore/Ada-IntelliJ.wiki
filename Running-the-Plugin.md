There are currently two ways to run the plugin in an IntelliJ IDE.

## Using Gradle (recommended)

This is the easier and recommended method as it does not require any additional installation, not even an IntelliJ IDE! The [gradle](https://gradle.org/) wrapper takes care of fetching all the dependencies, including an appropriate version of IntelliJ IDEA, and running it in a sandboxed environment with the plugin installed.

Even though the plugin should in general never affect the configuration of the IDE instance in which it is installed, this may still happen due to a bug that might appear during the development phase, which is why this method is recommended as it does not involve installing the plugin to your IntelliJ IDEA (or other IntelliJ IDE) installation. If however you wish to try the plugin without giving up all your IDE configurations, then you may proceed with [Installing the plugin from disk](#installing-the-plugin-from-disk) at your own risk.

### Steps

## Installing the plugin from disk
