Um die Applikation zu builden wird Gradle verwendet. Es sollte vorgegeben Tasks genutzt werden um die Applikation zu builden, testen und das Erstellen des Artifacts.

#### Dependencies
Gradle:
```groovy
dependencies {
    compile group: <group_id>, name: <artifact> [, version: <version>]
    ...
}
```
Mehr info: https://gradle.org/docs/current/userguide/dependency_management.html#sub:module_dependencies

SBT:
```
libraryDependencies ++= Seq(
  <group_id> % <artifact> % <version>
  ...
)
```
Mehr Info: http://www.scala-sbt.org/0.13/tutorial/Library-Dependencies.html