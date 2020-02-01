## Introduction
PlayerParticles contains an API for manipulating a player's particles. This API is still in its early stages, if you have any suggestions or find any problems, please create an [issue](https://github.com/Esophose/PlayerParticles/issues/new). 

## Setup
I recommend that you use either Gradle or Maven to include the dependency for PlayerParticles in your project. Do not shade the entire plugin into your jar, it should only be added as an implementation. An alternative to using a dependency manager is to download the jar and reference it within your IDE manually.

Replace `$VERSION$` with the version of the plugin you are using. Versions 7.0 and newer are available.

### Gradle

```groovy
repositories {
    maven { 
        url = 'https://repo.codemc.org/repository/maven-public/' 
    }
}

dependencies {
    implementation 'dev.esophose:playerparticles:$VERSION$'
}
```

### Maven

```xml
<repositories>
    <repository>
        <id>codemc-repo</id>
        <url>https://repo.codemc.org/repository/maven-public/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>dev.esophse</groupId>
        <artifactId>playerparticles</artifactId>
        <version>$VERSION$</version>
    </dependency>
</dependencies>
```

## Usage
For details on how to use the API, the following pages are available:
* [Objects](https://github.com/Esophose/PlayerParticles/wiki/API-Objects)
* [API Methods](https://github.com/Esophose/PlayerParticles/wiki/API-Methods)
* [Custom Styles](https://github.com/Esophose/PlayerParticles/wiki/API-Custom-Styles)