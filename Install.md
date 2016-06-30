# Installation Instructions

## IDE
Ontobuilder Research Environment is a Java-based maven project. Therefore, it is recommended to use IntelliJ IDEA which has built-in support for maven and git. 

## Dependencies
As a maven project, ORE takes most of it's dependencies from maven central. However, we do rely on some non-standard code that is not available from public repositories. The following table details those jars which you need to install from the project lib folder into your maven repository. 

| Jar  | Source | Group ID | Artifact ID | Version |
| ------------- | ------------- | --- | --- | --- |
| amc_cli.jar | SAP AMC - NisB Project  | `com.sap.research` | `AMC-CLI` | `1.0-SNAPSHOT` |
| cesm.jar  | CESM paper by Haggai Roitman  | `ac.technion.schemamatching` | `CESM` | `1.0-SNAPSHOT` |

To install a jar, create a maven run configuration with the following parameters:
`install:install-file -Dfile=path/to/someJar.jar -DgroupId=my.group.id -DartifactId=myArtifact -Dversion=myVersion -Dpackaging=jar`