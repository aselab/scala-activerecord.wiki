You can use test helper for [specs2](http://etorreborre.github.com/specs2/).

### add sbt settings

Add the following settings in build.sbt or project/Build.scala.

```scala
libraryDependencies ++= Seq(
  "com.github.aselab" % "scala-activerecord" % "0.2-SNAPSHOT",
  "com.github.aselab" % "scala-activerecord-specs" % "0.2-SNAPSHOT" % "test"
)

resolvers ++= Seq(
  "Sonatype OSS Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots"
)
```

### application.conf example

`run.mode` is `test` in Test.

```scala
test {
  schema = "models.Tables"
  driver = "org.h2.Driver"
  jdbcurl = "jdbc:h2:mem:test"
}

```

### Test examples

```scala
import com.github.aselab.activerecord._

object SomeModelSpecs extends ActiveRecordSpecification {
  // override database configuration
  override val config = Map("schema" -> "com.example.models.Tables")

  "sample" should {
    // Some specifications code
  }
}
```

### Auto rollback for each created examples

With mixin `com.github.aselab.activerecord.AutoRollback` trait, automatically rollback for each created examples:

```scala
import com.github.aselab.activerecord._

object SomeModelSpecs extends ActiveRecordSpecification with AutoRollback {
  "context" should {
    "specification example1" in {
       SomeModel("test1").create
       SomeModel("test2").create
       SomeModel("test3").create
       SomeModel.count mustEqual 3
    }

    "specification example2" in {
       SomeModel.count mustEqual 0
    }
  }
}
```
