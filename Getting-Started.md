SuperSLiM is easy to include in your project and to use.
## Adding to your project
**Lastest Packaged Version**  
[![Maven central version](https://maven-badges.herokuapp.com/maven-central/com.tonicartos/superslim/badge.svg?style=flat-square)](https://maven-badges.herokuapp.com/maven-central/com.tonicartos/superslim)

### Gradle
The easiest way to add SuperSLiM to your project is to register it as a dependency in your build.gradle file. Substitute VERSION with the number given in the badge above, or + if you always want to use the latest version available.
```
dependencies {
    compile 'com.tonicartos:superslim:VERSION'
}
```
### Legacy Maven
For people using maven as a build system the following may be useful. Substitute VERSION with the latest version number displayed in the maven badge above.
```
<dependency>
    <groupId>com.tonicartos</groupId>
    <artifactId>superslim</artifactId>
    <version>VERSION</version>
</dependency>
```
### Other
**Manual AAR with Gradle**  
The .aar file for SuperSLiM is available from Maven Central and can be added manually to your libs folder inside your project. Add the following to your build.gradle file to compile .aar packages in your lib folder.
```
dependencies {
     compile fileTree(include ['*.aar'], dir: 'libs')
}
```
## Basic usage