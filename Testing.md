### add sbt settings

Add the following settings in build.sbt or project/Build.scala.

```scala
libraryDependencies ++= Seq(
  "com.github.aselab" % "scala-activerecord" % "0.2-SNAPSHOT",
  "com.github.aselab" % "scala-activerecord-spec" % "0.2-SNAPSHOT" % "test"
)

resolvers ++= Seq(
  "Sonatype OSS Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots"
)
```

### application.conf example

```scala
test {
  schema = "models.Tables"
  driver = "org.h2.Driver"
  jdbcurl = "jdbc:h2:mem:test"
}

```


