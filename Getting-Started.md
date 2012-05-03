# Getting Started

## Library dependencies
 
The latest version of scala-activerecord is `0.1-SNAPSHOT`.

### Simple Build Tool (SBT)

Add the following settings in `build.sbt` or `project/Build.scala`.
> **Note :** SLF4J and JDBC driver are optional.

```scala
libraryDependencies ++= Seq(
  "com.github.aselab" % "scala-activerecord" % "0.1-SNAPSHOT",
  "org.slf4j" % "slf4j-nop" % "1.6.4", // other options are: slf4j-simple, logback-classic, etc...
  "com.h2database" % "h2" % "1.3.157" // See Supported databases, below.
)

resolvers ++= Seq(
  "aselab repo" at "http://aselab.github.com/maven/",
  "typesafe repo" at "http://repo.typesafe.com/typesafe/releases/"
)
```

### Maven

Add the following settings in pom.xml.

```xml
<dependencies>
  <dependency>
    <groupId>com.github.aselab</groupId>
    <artifactId>scala-activerecord</artifactId>
    <version>0.1-SNAPSHOT</version>
  </dependency>
  <dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-nop</artifactId>
    <version>1.6.4</version>
  </dependency>
  <dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>1.3.157</version>
  </dependency>
</dependencies>
...
<repositories>
  <repository>
    <id>aselab.github.com</id>
    <name>aselab repo</name>
    <url>http://aselab.github.com/maven/</url>
  </repository>
  <repository>
    <id>repo-releases.typesafe.com</id>
    <name>typesafe repo</name>
    <url>http://repo.typesafe.com/typesafe/releases/</url>
  </repository>
</repositories>
```

## Supported databases

### H2 (default)

dependency:
```scala
"com.h2database" % "h2" % "1.3.157"
```

### MySQL

dependency:
```scala
"mysql" % "mysql-connector-java" % "5.1.10"
```

### PostgreSQL

dependency:
```scala
"postgresql" % "postgresql" % "8.4-701.jdbc4"
```