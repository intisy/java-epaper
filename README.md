# Java EPaper

Archives containing JAR files are available as [releases](https://github.com/intisy/java-epaper/releases).

## What is java-epaper?

Java-epaper drives SPI e-paper displays from Java.

## Usage in private projects

 * Maven (inside the `pom.xml` file)
```xml
  <repository>
      <id>github</id>
      <url>https://maven.pkg.github.com/intisy/java-epaper</url>
      <snapshots><enabled>true</enabled></snapshots>
  </repository>
  <dependency>
      <groupId>io.github.intisy</groupId>
      <artifactId>java-epaper</artifactId>
      <version>1.0.0</version>
  </dependency>
```

 * Maven (inside the `settings.xml` file)
```xml
  <servers>
      <server>
          <id>github</id>
          <username>your-username</username>
          <password>your-access-token</password>
      </server>
  </servers>
```

 * Gradle (inside the `build.gradle.kts` or `build.gradle` file)
```groovy
  repositories {
      maven {
          url "https://maven.pkg.github.com/intisy/java-epaper"
          credentials {
              username = "<your-username>"
              password = "<your-access-token>"
          }
      }
  }
  dependencies {
      implementation 'io.github.intisy:java-epaper:1.0.0'
  }
```

## Usage in public projects

 * Gradle (inside the `build.gradle.kts` or `build.gradle` file)
```groovy
  plugins {
      id "io.github.intisy.github-gradle" version "1.3.7"
  }
  dependencies {
      githubImplementation "intisy:java-epaper:1.0.0"
  }
```

Once you have it installed you can use it like so:

Java-epaper is a driver for e-paper (e-ink) panels attached over SPI, aimed at single board
computers such as the Raspberry Pi.

Scope:
  * [ ] - SPI transport
  * [ ] - Panel initialisation and power sequencing
  * [ ] - Full refresh
  * [ ] - Partial refresh
  * [ ] - 1-bit and greyscale framebuffers

The library is an early skeleton: the packaging, publishing and CI are in place, the driver is not
written yet.

## License

[![Apache License 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
