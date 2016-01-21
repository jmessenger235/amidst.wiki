The build process is configured via the file `src/main/resources/amidst/metadata.properties`. For example the `<filename>` is taken from the variable `amidst.build.filename`.

Amidst uses maven for its build process. Here are the steps to build from source:

* `mvn clean`
* `mvn install`
 
This will place the jar file under `target/<filename>.jar`.

To build the wrapper for mac, follow these steps:

* `mvn clean`
* `mvn install`
* `mvn package -DskipTests=true -f travis-ci/wrapper-for-mac/pom.xml`
* `bash travis-ci/scripts/zip-and-move-wrapper-for-mac.sh`

This will place the zip file under `target/<filename>.zip`.

To build the wrapper for windows, follow these steps:

* `mvn clean`
* `mvn install`
* `mvn package -DskipTests=true -f travis-ci/wrapper-for-windows/pom.xml`

This will place the exe file under `target/<filename>.exe`.

The `zip-and-move-wrapper-for-mac.sh` bash script simply creates a zip file from the directory located at `travis-ci/wrapper-for-mac/target/<filename>/`. You can also do this by yourself.

All of these steps are also executed by travis-ci to create a new release. However the regular travis-ci build will not create the wrappers for mac and windows.

The command `mvn clean` will actually install a dependency that is not available from a public maven repository to the local maven repository, so it is necessary to execute.