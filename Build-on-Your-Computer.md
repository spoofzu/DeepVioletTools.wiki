## Build DeepVioletTools from source with Maven

To build DeepVioletTools from the command line with Maven do the following from the project root.
```
mvn clean
mvn install
```
You will find the dvCMD.jar and dvUI.jar commands in your ${project.basedir}/target folder.  That's it, nothing fancy.

## Build DeepViolet reference cases from Eclipse

Building from Eclipse is unremarkable.  The DeepViolet API dependency is included in the project pom.xml.  The DeepViolet API and dependencies will be included by Maven.
